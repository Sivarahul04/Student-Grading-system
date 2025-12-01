# Student Grading System

A comprehensive web-based student grading system designed for educational institutions. The system supports multiple grade levels, subjects, and provides separate interfaces for teachers and parents.

## 🌟 Features

### For Teachers
- **Multi-grade Support**: Handles Pre-KG through 12th Std
- **Stream Management**: Supports different streams for 11th-12th classes
- **Subject Configuration**: 
  - Pre-KG to UKG: Tamil, English, Maths, Rhymes, Drawing
  - 1st-10th Std: Tamil, English, Maths, Science, Social Science
  - 11th-12th Std: Multiple streams with specialized subjects
- **Manual Entry**: Add individual students with all subject marks
- **Excel Upload**: Bulk import student data from Excel files
- **Rank Calculation**: Automatically calculate class ranks
- **Edit/Delete**: Modify or remove student records
- **Filter & Search**: View students by class and section
- **Data Persistence**: All data stored in browser localStorage

### For Parents
- **Secure Login**: Students name as username, roll number as password
- **Comprehensive Progress View**: Complete academic performance
- **Visual Charts**: Interactive progress visualization
- **Subject-wise Analysis**: Detailed breakdown by subject
- **Performance Indicators**: Color-coded grade system
- **Real-time Updates**: See latest marks and ranks

## 🚀 Getting Started

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- No server setup required - runs entirely in the browser

### Installation
1. Download all project files
2. Open `index.html` in your web browser
3. Start using the system immediately

### Login Credentials

#### Teacher Access
- **Username**: `teacher`
- **Password**: `admin123`

#### Parent Access
- **Username**: Student's full name (as entered by teacher)
- **Password**: Student's roll number

## 📖 Usage Guide

### For Teachers

#### 1. Adding Students Manually
1. Login as teacher
2. Go to "Add Students & Marks" section
3. Fill in student details:
   - Name with Initial
   - Class (Pre-KG through 12th Std)
   - Section (A or B)
   - Roll Number
   - Stream (for 11th-12th Std only)
4. Subject marks input fields appear automatically based on class
5. Enter marks (0-100) for each subject
6. Click "Add Student"

#### 2. Uploading Excel Data
1. Prepare Excel file with format:
   ```
   Name | Roll Number | Class | Section | Stream | Subject1 | Subject2 | Subject3 | Subject4 | Subject5 | Subject6
   ```
2. Click "Upload Excel Sheet"
3. Select your Excel file
4. Click "Upload & Process"

#### 3. Managing Students
- **View Students**: All students listed in sortable table
- **Filter**: Use class and section filters
- **Edit**: Click "Edit" button to modify student details
- **Delete**: Click "Delete" button to remove students
- **Calculate Ranks**: Click "Calculate Ranks" for class rankings

#### 4. Parent Panel Access
- Teachers can switch to "Parent Panel" tab to view how parents see the data
- Useful for testing and understanding parent perspective

### For Parents

#### 1. Accessing Student Progress
1. Login with student's name as username
2. Use roll number as password
3. Automatically see your child's progress

#### 2. Understanding the Progress View
- **Student Information**: Basic details and rank
- **Performance Summary**: Total marks, average, grade
- **Subject-wise Progress**: Individual subject performance with progress bars
- **Visual Chart**: Graphical representation of all subjects

## 📊 Subject Configuration

### Pre-KG to UKG (5 Subjects)
- Tamil
- English  
- Maths
- Rhymes
- Drawing

### 1st to 10th Std (5 Subjects)
- Tamil
- English
- Maths
- Science
- Social Science

### 11th-12th Std - Maths Biology Stream (6 Subjects)
- Tamil
- English
- Maths
- Chemistry
- Physics
- Biology

### 11th-12th Std - Computer Science Stream (6 Subjects)
- English
- Tamil
- Maths
- Chemistry
- Physics
- Computer Science

### 11th-12th Std - Computer Applications Stream (6 Subjects)
- Tamil
- English
- Accountancy
- Commerce
- Computer Applications
- Economics

## 🎯 Grade System

The system uses a standard grading scale:
- **A Grade**: 90-100% (Excellent)
- **B Grade**: 80-89% (Very Good)
- **C Grade**: 70-79% (Good)
- **D Grade**: 60-69% (Satisfactory)
- **F Grade**: Below 60% (Needs Improvement)

## 📁 File Structure

```
student-grading-system/
├── index.html          # Main application file
└── README.md          # This documentation
```

## 💾 Data Storage

- All student data is stored in browser's localStorage
- Data persists across browser sessions
- Clear data by clearing browser storage

## 🔧 Technical Details

### Frontend Technologies
- **HTML5**: Semantic markup
- **CSS3**: Styling with Tailwind CSS
- **JavaScript**: Dynamic functionality
- **Chart.js**: Progress visualization (if integrated)
- **SheetJS**: Excel file processing

### Browser Compatibility
- Chrome 70+
- Firefox 65+
- Safari 12+
- Edge 79+

### Security Features
- Role-based access control
- Secure login validation
- No server-side data storage
- Client-side data encryption (localStorage)

## 🔄 Data Export/Backup

### Manual Backup
1. Go to browser developer tools
2. Open Application/Storage tab
3. Find localStorage key 'students'
4. Copy the data for backup

### Data Recovery
1. Login as teacher
2. Use Excel upload feature to import backed-up data
3. Or manually re-enter student information

## 📞 Support

### Common Issues
1. **Login Problems**: 
   - Check username spelling
   - Verify roll number for parent login
   - Use exact credentials for teacher

2. **Subject Issues**:
   - Ensure class selection is correct
   - Choose appropriate stream for 11th-12th Std
   - Refresh page if subjects don't appear

3. **Data Not Saving**:
   - Check browser localStorage is enabled
   - Don't use private/incognito mode
   - Ensure JavaScript is enabled

### Troubleshooting
- Clear browser cache if experiencing issues
- Update browser to latest version
- Check browser console for error messages

## 🚀 Future Enhancements

Planned features for future versions:
- Student photo management
- Attendance tracking
- Report card generation
- Multi-term progress tracking
- Parent notifications
- Mobile app version
- Cloud storage integration

## 📝 Version History

### v1.0 (Current)
- Basic grading system
- Manual entry and Excel upload
- Role-based access
- Progress visualization
- Rank calculation

## 📄 License

This project is developed for educational purposes. Free to use and modify for educational institutions.

---

**Developed with ❤️ for better education management**
