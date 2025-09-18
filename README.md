# assignment-2
Write a SQL Server Trigger to Automatically Update Patient Records  Design a trigger that updates a patient's record automatically when a new appointment is scheduled or an existing appointment is updated. The trigger should update the patient's appointment history and notify the doctor about the changes.
-- Sample tables
CREATE TABLE dbo.Doctors (
    DoctorID INT PRIMARY KEY,
    DoctorName NVARCHAR(200),
    Email NVARCHAR(200)
);

CREATE TABLE dbo.Patients (
    PatientID INT PRIMARY KEY,
    PatientName NVARCHAR(200),
    LastAppointmentDate DATETIME NULL,
    AppointmentCount INT DEFAULT 0
);

CREATE TABLE dbo.Appointments (
    AppointmentID INT IDENTITY PRIMARY KEY,
    PatientID INT NOT NULL,
    DoctorID INT NOT NULL,
    AppointmentDate DATETIME NOT NULL,
    Status NVARCHAR(50) NOT NULL, -- e.g., Scheduled, Completed, Cancelled
    Notes NVARCHAR(4000) NULL,
    CONSTRAINT FK_App_Patient FOREIGN KEY (PatientID) REFERENCES dbo.Patients(PatientID),
    CONSTRAINT FK_App_Doctor FOREIGN KEY (DoctorID) REFERENCES dbo.Doctors(DoctorID)
);

-- History table to record appointment snapshots
CREATE TABLE dbo.PatientAppointmentHistory (
    HistoryID INT IDENTITY PRIMARY KEY,
    AppointmentID INT,
    PatientID INT,
    DoctorID INT,
    AppointmentDate DATETIME,
    Status NVARCHAR(50),
    Notes NVARCHAR(4000),
    ChangedAt DATETIME DEFAULT SYSUTCDATETIME(),
    ChangeType NVARCHAR(10) -- 'INSERT' or 'UPDATE'
);

CREATE OR ALTER TRIGGER dbo.trg_AfterAppointmentChange
ON dbo.Appointments
AFTER INSERT, UPDATE
AS
BEGIN
    SET NOCOUNT ON;

    BEGIN TRY
        -- 1) INSERT into PatientAppointmentHistory for each new/updated row
        INSERT INTO dbo.PatientAppointmentHistory (
            AppointmentID, PatientID, DoctorID, AppointmentDate, Status, Notes, ChangeType, ChangedAt
        )
        SELECT 
            i.AppointmentID,
            i.PatientID,
            i.DoctorID,
            i.AppointmentDate,
            i.Status,
            i.Notes,
            CASE WHEN d.AppointmentID IS NULL THEN 'INSERT' ELSE 'UPDATE' END AS ChangeType,
            SYSUTCDATETIME()
        FROM inserted i
        LEFT JOIN deleted d ON i.AppointmentID = d.AppointmentID; -- if deleted exists -> it's an update, otherwise insert

        -- 2) Update aggregate fields on Patients (recalculate per affected PatientID)
        ;WITH AffectedPatients AS (
            SELECT DISTINCT PatientID
            FROM inserted
            WHERE PatientID IS NOT NULL
        )
        -- Update LastAppointmentDate from actual Appointments (best practice: authoritative source)
        UPDATE p
        SET 
            p.LastAppointmentDate = agg.MaxApptDate,
            p.AppointmentCount = agg.TotalAppts
        FROM dbo.Patients p
        INNER JOIN (
            SELECT 
                a.PatientID,
                MAX(a.AppointmentDate) AS MaxApptDate,
                COUNT(*) AS TotalAppts
            FROM dbo.Appointments a
            INNER JOIN AffectedPatients ap ON a.PatientID = ap.PatientID
            WHERE a.Status <> 'Cancelled'  -- optional: exclude cancelled if desired
            GROUP BY a.PatientID
        ) agg
            ON p.PatientID = agg.PatientID;

        -- 3) Notify doctors for affected appointments (use Database Mail)
        -- Aggregate appointment info per doctor to build an email body (handles multi-row)
        ;WITH AffectedDoctors AS (
            SELECT DISTINCT DoctorID
            FROM inserted
            WHERE DoctorID IS NOT NULL
        )
        SELECT DoctorID
        INTO #AffectedDoctors
        FROM AffectedDoctors;

        -- For each doctor, build a summary and send an email.
        DECLARE @DoctorID INT;
        DECLARE @DoctorEmail NVARCHAR(200);
        DECLARE @DoctorName NVARCHAR(200);
        DECLARE @Subject NVARCHAR(200);
        DECLARE @Body NVARCHAR(MAX);
        DECLARE @ProfileName SYSNAME = N'MyDBMailProfile'; -- <-- change to your mail profile

        DECLARE doc_cursor CURSOR LOCAL FAST_FORWARD FOR
        SELECT DoctorID FROM #AffectedDoctors;

        OPEN doc_cursor;
        FETCH NEXT FROM doc_cursor INTO @DoctorID;

        WHILE @@FETCH_STATUS = 0
        BEGIN
            -- find doctor's email and name
            SELECT 
                @DoctorEmail = Email,
                @DoctorName = DoctorName
            FROM dbo.Doctors
            WHERE DoctorID = @DoctorID;

            -- Build subject
            SET @Subject = CONCAT('Appointment updates for Dr. ', ISNULL(@DoctorName, CAST(@DoctorID AS NVARCHAR(20))));

            -- Build a body listing the changed appointments for this doctor.
            ;WITH ChangedAppts AS (
                SELECT 
                    i.AppointmentID,
                    i.PatientID,
                    p.PatientName,
                    i.AppointmentDate,
                    i.Status,
                    i.Notes,
                    CASE WHEN d.AppointmentID IS NULL THEN 'New' ELSE 'Updated' END AS ChangeKind
                FROM inserted i
                LEFT JOIN deleted d ON i.AppointmentID = d.AppointmentID
                LEFT JOIN dbo.Patients p ON i.PatientID = p.PatientID
                WHERE i.DoctorID = @DoctorID
            )
            SELECT @Body = 
                'Hello ' + ISNULL(@DoctorName, '') + ',' + CHAR(13) + CHAR(10) +
                'The following appointments were scheduled/updated:' + CHAR(13)+CHAR(10) +
                ISNULL((
                    SELECT 
                        ' - [' + ChangeKind + '] ApptID: ' + CAST(AppointmentID AS NVARCHAR(20))
                        + ', Patient: ' + ISNULL(PatientName, CAST(PatientID AS NVARCHAR(20)))
                        + ', Date: ' + CONVERT(NVARCHAR(30), AppointmentDate, 120)
                        + ', Status: ' + ISNULL(Status, '')
                        + COALESCE(', Notes: ' + LEFT(Notes, 200),'')
                        + CHAR(13)+CHAR(10)
                    FROM ChangedAppts ca
                    ORDER BY ca.AppointmentDate, ca.AppointmentID
                    FOR XML PATH(''), TYPE
                ).value('.', 'NVARCHAR(MAX)'), ' (no details)') +
                CHAR(13)+CHAR(10) + 'Regards, ' + CHAR(13)+CHAR(10) + 'Your Clinic System';

            -- Only send if we have an email address and body has content
            IF @DoctorEmail IS NOT NULL AND LEN(RTRIM(@DoctorEmail)) > 0 AND LEN(ISNULL(@Body,'')) > 0
            BEGIN
                EXEC msdb.dbo.sp_send_dbmail
                    @profile_name = @ProfileName,
                    @recipients = @DoctorEmail,
                    @subject = @Subject,
                    @body = @Body;
            END

            FETCH NEXT FROM doc_cursor INTO @DoctorID;
        END

        CLOSE doc_cursor;
        DEALLOCATE doc_cursor;

        DROP TABLE IF EXISTS #AffectedDoctors;
    END TRY
    BEGIN CATCH
        -- Handle errors: raise and log if desired
        DECLARE @ErrorMessage NVARCHAR(4000) = ERROR_MESSAGE();
        DECLARE @ErrorNumber INT = ERROR_NUMBER();
        DECLARE @ErrorSeverity INT = ERROR_SEVERITY();
        DECLARE @ErrorState INT = ERROR_STATE();
        DECLARE @ErrorLine INT = ERROR_LINE();

        -- You can log to an error table here. For simplicity, re-throw:
        RAISERROR('Trigger error: %s (Number %d, Severity %d, State %d, Line %d)', 
                  16, 1, @ErrorMessage, @ErrorNumber, @ErrorSeverity, @ErrorState, @ErrorLine);
        ROLLBACK;
    END CATCH
END;
GO

