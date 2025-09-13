# Screenshot Requirements for CCRM Project

## Required Screenshots to Capture

### 1. JDK Installation Screenshot
- **Command**: `java -version`
- **Expected Output**: 
  ```
  java version "21" 2023-09-19 LTS
  Java(TM) SE Runtime Environment (build 21+35-LTS-2513)
  Java HotSpot(TM) 64-Bit Server VM (build 21+35-LTS-2513, mixed mode, sharing)
  ```
- **File Name**: `01_java_version.png`

### 2. IDE Setup Screenshots
- **Eclipse Project Creation**: Screenshot of Eclipse project creation wizard
- **Package Explorer**: Screenshot showing the complete project structure
- **File Names**: `02_eclipse_project_wizard.png`, `03_project_structure.png`

### 3. Application in Action Screenshots
- **Main Menu**: Screenshot of the CCRM main menu
- **Student Management**: Screenshot of student management sub-menu
- **Transcript Output**: Screenshot showing a generated transcript
- **Course Listing**: Screenshot showing course listing with data
- **File Names**: `04_main_menu.png`, `05_student_menu.png`, `06_transcript.png`, `07_course_listing.png`

### 4. File System Output Screenshots
- **Data Export**: Screenshot of generated CSV files in data folder
- **Backup Folders**: Screenshot of timestamped backup directories
- **File Names**: `08_exported_data.png`, `09_backup_folders.png`

## Steps to Take Screenshots

1. Open Windows Snipping Tool or use Print Screen
2. Capture each required screen as listed above
3. Save with the specified file names in the screenshots folder
4. Ensure all text is clearly readable

## Running Commands for Screenshots

### Application Demo:
```bash
java -cp src/main/java edu.ccrm.cli.CCRMApp
```

### Generate Sample Data Export:
1. Run application
2. Go to "4. Import/Export Data"
3. Select "1. Export Data"

### Generate Sample Backup:
1. Run application  
2. Go to "5. Backup Operations"
3. Select "1. Create Backup"

### Generate Sample Transcript:
1. Run application
2. Go to "6. Generate Transcripts" 
3. Select "1. Generate Full Transcript"
4. Enter student registration number: "2024001"
