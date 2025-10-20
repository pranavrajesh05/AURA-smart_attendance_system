# Aura-App


### To-do
- ~~Login and Authentication~~
- - ~~Calender~~
- - ~~Schedule fetch~~
- Forgot Password
- Host Backend (endpoint) in Remote Vm for All time spin up
- gpu processing endpoint configuration to app


![aura-refined-bg-remove](https://github.com/user-attachments/assets/85e80741-53bb-4142-a751-7606535a3384)


  
## Main Attendance logic

### index.tsx (For both A and B Batch, Button Enabled)

```

import { View, Text, ScrollView, TouchableOpacity, StyleSheet, ActivityIndicator } from 'react-native';
import { Book, Clock } from 'lucide-react-native';
import { useAuth } from '@/hooks/useAuth';
import { useEffect, useState } from 'react';
import { Calendar } from 'react-native-calendars';

// Define types for the schedule
interface ScheduleItem {
  day: string;
  start: string;
  end: string;
  subject?: string;
}

interface BatchSchedule {
  [batchName: string]: ScheduleItem[];
}

interface Course {
  id: string;
  courseName: string;
  courseCode: string;
}

// Type for calendar marked dates
interface MarkedDates {
  [date: string]: {
    selected?: boolean;
    marked?: boolean;
    dotColor?: string;
    selectedColor?: string;
  }
}

const DAYS = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday'];

// Helper function to get upcoming week's dates (today and future days)
const getUpcomingWeekDates = () => {
  const today = new Date();
  const currentDay = today.getDay(); // 0 is Sunday, 1 is Monday, etc.
  const weekDates = [];
  
  // Include today's date
  weekDates.push(new Date(today));
  
  // Add remaining days of the week
  for (let i = 1; i < 7; i++) {
    const date = new Date(today);
    date.setDate(today.getDate() + i);
    // Only include weekdays (Monday to Friday)
    if (date.getDay() !== 0 && date.getDay() !== 6) {
      weekDates.push(date);
    }
    // Stop once we have dates for 5 days
    if (weekDates.length >= 5) break;
  }
  
  return weekDates;
};

// API URL - replace with your actual API endpoint
const API_URL = 'http://192.168.148.111:5000';

export default function HomeScreen() {
  const { user } = useAuth();
  const [schedule, setSchedule] = useState<BatchSchedule>({ 'A': [], 'B': [] }); // Initialize with both batches
  const [courses, setCourses] = useState<Course[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState('');
  const [selectedBatch, setSelectedBatch] = useState<string>('A'); // Default to Batch A
  const [selectedDate, setSelectedDate] = useState('');
  const [markedDates, setMarkedDates] = useState<MarkedDates>({});
  const upcomingDates = getUpcomingWeekDates();

  useEffect(() => {
    if (user?.username) {
      fetchSchedule(user.username);
      fetchCourses(user.username);

      // Set today as the initially selected date
      const today = new Date();
      const formattedDate = today.toISOString().split('T')[0]; // YYYY-MM-DD format
      setSelectedDate(formattedDate);
      
      // Mark today's date
      setMarkedDates({
        [formattedDate]: {
          selected: true,
          selectedColor: '#6366F1',
        }
      });
    } else {
      setLoading(false);
    }
  }, [user]);

  // Add effect to update displayed schedule when batch changes
  useEffect(() => {
    console.log("Selected batch changed to:", selectedBatch);
  }, [selectedBatch]);

  const handleDateSelect = (day: any) => {
    const selectedDate = day.dateString;
    
    // Update the selected date
    setSelectedDate(selectedDate);
    
    // Update marked dates to highlight the selected date
    setMarkedDates({
      [selectedDate]: {
        selected: true,
        selectedColor: '#6366F1',
      }
    });
  };

  const fetchSchedule = async (username: string) => {
    try {
      console.log("Fetching schedule for:", username);
      const response = await fetch(`${API_URL}/schedule/${username}`);
      
      if (!response.ok) {
        throw new Error(`Server responded with status: ${response.status}`);
      }
      
      const data = await response.json();
      console.log("Raw schedule data received:", JSON.stringify(data));
      
      if (data && data.schedule) {
        // Create a new schedule object with empty arrays as defaults
        const normalizedSchedule: BatchSchedule = {
          'A': [],
          'B': []
        };
        
        // Copy any existing schedule data
        if (data.schedule.A && Array.isArray(data.schedule.A)) {
          normalizedSchedule.A = data.schedule.A;
        }
        
        if (data.schedule.B && Array.isArray(data.schedule.B)) {
          normalizedSchedule.B = data.schedule.B;
        }
        
        console.log("Normalized schedule:", JSON.stringify(normalizedSchedule));
        setSchedule(normalizedSchedule);
      } else {
        console.warn("No schedule data in response");
      }
    } catch (err) {
      console.error('Error fetching schedule:', err);
      setError('Network error. Please try again.');
    } finally {
      setLoading(false);
    }
  };

  const fetchCourses = async (username: string) => {
    try {
      const response = await fetch(`${API_URL}/assignedCourses/${username}`);
      
      if (!response.ok) {
        throw new Error(`Server responded with status: ${response.status}`);
      }
      
      const data = await response.json();
      
      if (data && data.courses) {
        setCourses(data.courses);
      } else {
        console.warn("No courses data in response");
        setCourses([]);
      }
    } catch (err) {
      console.error('Error fetching courses:', err);
    }
  };

  // Get schedule for selected batch
  const getBatchSchedule = (): ScheduleItem[] => {
    return schedule[selectedBatch] || [];
  };

  // Assigns subjects to schedule items for display purposes
  const getScheduleWithSubjects = (): ScheduleItem[] => {
    const batchSchedule = getBatchSchedule();
    if (batchSchedule.length === 0) return [];
    
    return batchSchedule.map((item, index) => ({
      ...item,
      subject: courses.length > 0 
        ? courses[index % courses.length].courseName 
        : `Subject ${index + 1}`
    }));
  };

  // Filter schedule for selected date
  const getSelectedDateSchedule = (): ScheduleItem[] => {
    if (!selectedDate) return [];
    
    const selectedDay = new Date(selectedDate).toLocaleDateString('en-US', { weekday: 'long' });
    const scheduleWithSubjects = getScheduleWithSubjects();
    
    return scheduleWithSubjects.filter(item => 
      item.day === selectedDay
    );
  };

  // Get upcoming schedule arranged by day with correct dates
  const getUpcomingSchedule = () => {
    const scheduleByDay: { [day: string]: { items: ScheduleItem[], date: Date } } = {};
    
    // Get the current date
    const today = new Date();
    
    // Process each day
    const scheduleItems = getScheduleWithSubjects();
    
    // Process each day of the week
    for (const day of DAYS) {
      // Find items for this day
      const dayItems = scheduleItems.filter(item => item.day === day);
      
      if (dayItems.length > 0) {
        // Get specific day of week number
        let targetDay;
        switch (day) {
          case 'Monday': targetDay = 1; break;
          case 'Tuesday': targetDay = 2; break;
          case 'Wednesday': targetDay = 3; break;
          case 'Thursday': targetDay = 4; break;
          case 'Friday': targetDay = 5; break;
          default: targetDay = 1; break;
        }
        
        // Get current day of week (0 = Sunday, 1 = Monday, etc.)
        const currentDay = today.getDay();
        
        // Calculate days to add to get to next occurrence of target day
        let daysToAdd = targetDay - currentDay;
        if (daysToAdd <= 0) {
          daysToAdd += 7; // Go to next week
        }
        
        // Create a new date for next occurrence
        const nextDate = new Date(today);
        nextDate.setDate(today.getDate() + daysToAdd);
        
        // Store in our map
        scheduleByDay[day] = {
          items: dayItems,
          date: nextDate
        };
      }
    }
    
    return scheduleByDay;
  };

  const renderBatchSelector = () => {
    // Fixed options for A and B batches
    const batches = ['A', 'B'];
    
    return (
      <View style={styles.batchSelector}>
        <Text style={styles.batchSelectorLabel}>Select Batch:</Text>
        <View style={styles.batchButtons}>
          {batches.map(batch => (
            <TouchableOpacity
              key={batch}
              style={[
                styles.batchButton,
                selectedBatch === batch && styles.selectedBatchButton
              ]}
              onPress={() => setSelectedBatch(batch)}
            >
              <Text style={[
                styles.batchButtonText,
                selectedBatch === batch && styles.selectedBatchButtonText
              ]}>
                {batch}
              </Text>
            </TouchableOpacity>
          ))}
        </View>
      </View>
    );
  };

  return (
    <View style={styles.container}>
      <View style={styles.header}>
        <Text style={styles.greeting}>Hello, {user?.name || 'Professor'}</Text>
        <Text style={styles.date}>{new Date().toLocaleDateString('en-US', { weekday: 'long', month: 'long', day: 'numeric' })}</Text>
      </View>

      <ScrollView style={styles.content} showsVerticalScrollIndicator={false}>
        {loading ? (
          <View style={styles.loadingContainer}>
            <ActivityIndicator size="large" color="#6366F1" />
          </View>
        ) : error ? (
          <View style={styles.errorContainer}>
            <Text style={styles.errorText}>{error}</Text>
          </View>
        ) : (
          <>
            {renderBatchSelector()}
            
            <View style={styles.section}>
              <Text style={styles.sectionTitle}>Schedule Calendar</Text>
              <View style={styles.calendarContainer}>
                <Calendar
                  onDayPress={handleDateSelect}
                  markedDates={markedDates}
                  theme={{
                    backgroundColor: '#ffffff',
                    calendarBackground: '#ffffff',
                    textSectionTitleColor: '#6366F1',
                    selectedDayBackgroundColor: '#6366F1',
                    selectedDayTextColor: '#ffffff',
                    todayTextColor: '#6366F1',
                    dayTextColor: '#1F2937',
                    textDisabledColor: '#d9e1e8',
                    dotColor: '#6366F1',
                    selectedDotColor: '#ffffff',
                    arrowColor: '#6366F1',
                    monthTextColor: '#1F2937',
                    indicatorColor: '#6366F1',
                  }}
                />
                
                {selectedDate && (
                  <View style={styles.selectedDateSchedule}>
                    <Text style={styles.selectedDateText}>
                      Schedule for {new Date(selectedDate).toDateString()}
                      {` - Batch ${selectedBatch}`}
                    </Text>
                    {getSelectedDateSchedule().length > 0 ? (
                      getSelectedDateSchedule().map((item, index) => (
                        <TouchableOpacity key={index} style={styles.scheduleCard}>
                          <Clock size={20} color="#6366F1" />
                          <View style={styles.scheduleInfo}>
                            <Text style={styles.scheduleTime}>{`${item.start} - ${item.end}`}</Text>
                            <Text style={styles.batchLabel}>Batch {selectedBatch}</Text>
                          </View>
                          <Text style={styles.scheduleSubject}>{item.subject}</Text>
                        </TouchableOpacity>
                      ))
                    ) : (
                      <Text style={styles.noScheduleText}>No classes scheduled for this day</Text>
                    )}
                  </View>
                )}
              </View>
            </View>

            <View style={styles.section}>
              <Text style={styles.sectionTitle}>Classes for this week</Text>
              {Object.keys(getUpcomingSchedule()).length > 0 ? (
                Object.entries(getUpcomingSchedule())
                  .sort(([, a], [, b]) => a.date.getTime() - b.date.getTime()) // Sort by date
                  .map(([day, { items, date }]) => {
                    // Make sure we have a valid date object
                    if (!(date instanceof Date) || isNaN(date.getTime())) {
                      // Default to current date if the date is invalid
                      date = new Date();
                    }
                    
                    // Explicitly format the date
                    const month = date.toLocaleString('en-US', { month: 'short' });
                    const dayNum = date.getDate();
                    
                    return (
                      <View key={day} style={styles.daySchedule}>
                        <Text style={styles.dayTitle}>
                          {`${day} (${month} ${dayNum})`}
                        </Text>
                        {items.map((item, itemIndex) => (
                          <TouchableOpacity key={itemIndex} style={styles.scheduleCard}>
                            <Clock size={20} color="#6366F1" />
                            <View style={styles.scheduleInfo}>
                              <Text style={styles.scheduleTime}>{`${item.start} - ${item.end}`}</Text>
                              <Text style={styles.batchLabel}>Batch {selectedBatch}</Text>
                            </View>
                            <Text style={styles.scheduleSubject}>{item.subject}</Text>
                          </TouchableOpacity>
                        ))}
                      </View>
                    );
                  })
              ) : (
                <Text style={styles.noScheduleText}>No upcoming classes for Batch {selectedBatch}</Text>
              )}
            </View>

            <View style={styles.section}>
              <Text style={styles.sectionTitle}>Assigned Courses</Text>
              <View style={styles.subjectsGrid}>
                {courses.length > 0 ? (
                  courses.map((course, index) => (
                    <TouchableOpacity key={index} style={styles.subjectCard}>
                      <Book size={24} color="#6366F1" />
                      <Text style={styles.subjectName}>{course.courseName}</Text>
                      <Text style={styles.courseCode}>{course.courseCode}</Text>
                    </TouchableOpacity>
                  ))
                ) : (
                  <Text style={styles.noScheduleText}>No courses assigned yet</Text>
                )}
              </View>
            </View>
          </>
        )}
      </ScrollView>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#fff',
  },
  header: {
    padding: 20,
    paddingTop: 60,
    backgroundColor: '#6366F1',
  },
  greeting: {
    fontFamily: 'Poppins-Bold',
    fontSize: 24,
    color: '#fff',
  },
  date: {
    fontFamily: 'Poppins-Regular',
    fontSize: 16,
    color: 'rgba(255, 255, 255, 0.8)',
    marginTop: 4,
  },
  content: {
    flex: 1,
    padding: 20,
  },
  loadingContainer: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    padding: 20,
    minHeight: 200,
  },
  errorContainer: {
    padding: 20,
    backgroundColor: '#FEE2E2',
    borderRadius: 12,
    marginBottom: 20,
  },
  errorText: {
    fontFamily: 'Poppins-Regular',
    fontSize: 16,
    color: '#EF4444',
    textAlign: 'center',
  },
  batchSelector: {
    marginBottom: 20,
  },
  batchSelectorLabel: {
    fontFamily: 'Poppins-SemiBold',
    fontSize: 16,
    color: '#1F2937',
    marginBottom: 8,
  },
  batchButtons: {
    flexDirection: 'row',
    flexWrap: 'wrap',
    gap: 10,
  },
  batchButton: {
    paddingVertical: 8,
    paddingHorizontal: 16,
    backgroundColor: '#F3F4F6',
    borderRadius: 8,
    borderWidth: 1,
    borderColor: '#E5E7EB',
  },
  selectedBatchButton: {
    backgroundColor: '#EEF2FF',
    borderColor: '#6366F1',
  },
  batchButtonText: {
    fontFamily: 'Poppins-Regular',
    fontSize: 14,
    color: '#4B5563',
  },
  selectedBatchButtonText: {
    color: '#6366F1',
    fontFamily: 'Poppins-SemiBold',
  },
  section: {
    marginBottom: 24,
  },
  sectionTitle: {
    fontFamily: 'Poppins-SemiBold',
    fontSize: 18,
    color: '#1F2937',
    marginBottom: 16,
  },
  calendarContainer: {
    backgroundColor: '#F9FAFB',
    borderRadius: 12,
    padding: 12,
    marginBottom: 8,
  },
  selectedDateSchedule: {
    marginTop: 16,
    paddingTop: 16,
    borderTopWidth: 1,
    borderTopColor: '#E5E7EB',
  },
  selectedDateText: {
    fontFamily: 'Poppins-SemiBold',
    fontSize: 16,
    color: '#6366F1',
    marginBottom: 8,
  },
  daySchedule: {
    marginBottom: 16,
  },
  dayTitle: {
    fontFamily: 'Poppins-SemiBold',
    fontSize: 16,
    color: '#4B5563',
    marginBottom: 8,
  },
  scheduleContainer: {
    gap: 12,
  },
  scheduleCard: {
    flexDirection: 'row',
    alignItems: 'center',
    backgroundColor: '#F3F4F6',
    borderRadius: 12,
    padding: 16,
    gap: 12,
    marginBottom: 8,
  },
  scheduleInfo: {
    flex: 1,
  },
  scheduleTime: {
    fontFamily: 'Poppins-SemiBold',
    fontSize: 14,
    color: '#6366F1',
  },
  batchLabel: {
    fontFamily: 'Poppins-Regular',
    fontSize: 12,
    color: '#4B5563',
    marginTop: 2,
  },
  scheduleSubject: {
    flex: 2,
    fontFamily: 'Poppins-Regular',
    fontSize: 14,
    color: '#1F2937',
  },
  noScheduleText: {
    fontFamily: 'Poppins-Regular',
    fontSize: 14,
    color: '#6B7280',
    fontStyle: 'italic',
    textAlign: 'center',
    padding: 16,
  },
  subjectsGrid: {
    flexDirection: 'row',
    flexWrap: 'wrap',
    gap: 12,
  },
  subjectCard: {
    width: '48%',
    backgroundColor: '#F3F4F6',
    borderRadius: 12,
    padding: 16,
    alignItems: 'center',
    gap: 8,
  },
  subjectName: {
    fontFamily: 'Poppins-SemiBold',
    fontSize: 14,
    color: '#1F2937',
    textAlign: 'center',
  },
  courseCode: {
    fontFamily: 'Poppins-Regular',
    fontSize: 12,
    color: '#6B7280',
    textAlign: 'center',
  },
});

```



### api.py

```
from flask import Flask, request, jsonify
from pymongo import MongoClient
from bson.objectid import ObjectId
import os
from datetime import datetime

app = Flask(__name__)

# Connect to MongoDB
def connect_to_db():
    client = MongoClient(os.getenv("MONGODB_URI", "mongodb://localhost:27017"))
    return client["attendance_system"]

db = connect_to_db()

@app.route("/", methods=["GET"])
def index():
    return jsonify({"message": "Attendance API is running"})

@app.route("/attendance/sessions", methods=["POST"])
def create_attendance_session():
    """Create a new attendance session"""
    try:
        # Get the first professor from the database
        professor = db.users.find_one({"role": "professor"})
        if not professor:
            return jsonify({"message": "No professor found in database"}), 404
            
        # Get the professor's batch and course
        if not professor.get("assignedBatches") or not len(professor["assignedBatches"]) > 0:
            return jsonify({"message": "Professor has no assigned batches"}), 400
            
        batch_id = professor["assignedBatches"][0]
        
        # Get course from assignedCourses or find one
        if professor.get("assignedCourses") and len(professor["assignedCourses"]) > 0:
            course_id = professor["assignedCourses"][0]
        else:
            # Find a course that has this batch assigned
            course = db.courses.find_one({"assignedBatches": batch_id})
            if not course:
                return jsonify({"message": "No course found for this batch"}), 404
            course_id = course["_id"]
        
        # Create a new session
        session = {
            "date": datetime.now(),
            "startTime": datetime.now(),
            "endTime": None,
            "batchId": batch_id,
            "courseId": course_id,
            "facultyId": professor["_id"],
            "status": "in-progress",
            "capturedImages": [],
            "createdAt": datetime.now(),
            "updatedAt": datetime.now()
        }
        
        result = db.attendanceSessions.insert_one(session)
        
        return jsonify({
            "message": "Attendance session created",
            "sessionId": str(result.inserted_id)
        }), 201
        
    except Exception as e:
        print(f"Error creating attendance session: {e}")
        return jsonify({"message": f"Error creating session: {str(e)}"}), 500

@app.route("/rfid/attendance", methods=["POST"])
def process_rfid_attendance():
    """Process RFID scan for attendance"""
    data = request.json
    rfid_tag = data.get("rfid_tag")
    
    if not rfid_tag:
        return jsonify({"message": "RFID tag is required"}), 400
    
    try:
        # Find the student by RFID tag
        student = db.students.find_one({"rfidTag": rfid_tag})
        if not student:
            return jsonify({"message": "No student found with this RFID tag"}), 404
        
        # Get the latest session
        session = db.attendanceSessions.find_one(
            {"status": "in-progress"},
            sort=[("createdAt", -1)]
        )
        
        if not session:
            return jsonify({"message": "No active attendance session found"}), 404
        
        # Find or create the attendance record for this session
        attendance_record = db.attendance.find_one({
            "date": session["date"].replace(hour=0, minute=0, second=0, microsecond=0),
            "batchId": session["batchId"],
            "courseId": session["courseId"]
        })
        
        if not attendance_record:
            # Create a new attendance record if it doesn't exist
            attendance_record = {
                "date": session["date"].replace(hour=0, minute=0, second=0, microsecond=0),
                "batchId": session["batchId"],
                "courseId": session["courseId"],
                "facultyId": session["facultyId"],
                "attendanceRecords": [],
                "createdAt": datetime.now(),
                "updatedAt": datetime.now()
            }
            db.attendance.insert_one(attendance_record)
            attendance_record = db.attendance.find_one({
                "date": session["date"].replace(hour=0, minute=0, second=0, microsecond=0),
                "batchId": session["batchId"],
                "courseId": session["courseId"]
            })
        
        # Check if student already has an attendance record
        student_record = None
        for record in attendance_record.get("attendanceRecords", []):
            if str(record.get("studentId")) == str(student["_id"]):
                student_record = record
                break
        
        if student_record:
            # Update existing record
            db.attendance.update_one(
                {"_id": attendance_record["_id"], "attendanceRecords.studentId": student["_id"]},
                {"$set": {
                    "attendanceRecords.$.rfidCheckIn.timestamp": datetime.now(),
                    "attendanceRecords.$.rfidCheckIn.status": True,
                    "updatedAt": datetime.now()
                }}
            )
        else:
            # Add new record for this student
            db.attendance.update_one(
                {"_id": attendance_record["_id"]},
                {"$push": {
                    "attendanceRecords": {
                        "studentId": student["_id"],
                        "rfidCheckIn": {
                            "timestamp": datetime.now(),
                            "status": True
                        },
                        "faceRecognition": {
                            "status": False,
                            "confidence": 0
                        },
                        "isPresent": False,
                        "isProxy": False
                    }
                },
                "$set": {"updatedAt": datetime.now()}}
            )
        
        return jsonify({
            "message": "Attendance recorded successfully",
            "student": {
                "id": str(student["_id"]),
                "name": student.get("name", ""),
                "rollNo": student.get("rollNo", "")
            }
        }), 200
        
    except Exception as e:
        print(f"Error processing RFID attendance: {e}")
        return jsonify({"message": f"Error processing attendance: {str(e)}"}), 500

if __name__ == "__main__":
    print("Starting test API server on http://localhost:5000")
    app.run(debug=True, host="0.0.0.0", port=5000)

```


## test_rfid.py

```
import requests
import json

# API base URL
API_URL = "http://localhost:5000"

def create_session():
    """Create a new attendance session"""
    print("\nCreating a new attendance session...")
    response = requests.post(f"{API_URL}/attendance/sessions", json={})
    
    if response.status_code == 201:
        print("Attendance session created successfully!")
        print(json.dumps(response.json(), indent=2))
        return response.json()["sessionId"]
    else:
        print(f"Error creating session: {response.status_code}")
        print(response.text)
        return None

def mark_attendance(rfid_tag):
    """Mark attendance for a student using RFID"""
    print(f"\nProcessing RFID tag: {rfid_tag}")
    response = requests.post(
        f"{API_URL}/rfid/attendance", 
        json={"rfid_tag": rfid_tag}
    )
    
    if response.status_code == 200:
        print(f"Attendance recorded for {response.json()['student']['rollNo']}")
        return response.json()
    else:
        print(f"Error recording attendance: {response.status_code}")
        print(response.text)
        return None

def main():
    """Simple test function"""
    print("=================================")
    print("RFID Attendance System Simple Test")
    print("=================================")
    
    # Test API connection
    try:
        response = requests.get(f"{API_URL}/")
        if response.status_code == 200:
            print("API connection successful!")
        else:
            print(f"API connection failed: {response.status_code}")
            return
    except Exception as e:
        print(f"API connection error: {str(e)}")
        return
    
    # Create a session
    session_id = create_session()
    
    if not session_id:
        print("Failed to create session. Exiting.")
        return
    
    # Test a single RFID tag
    rfid_tag = "05 3A 3E 02"  # CB.SC.U4AIE23015
    result = mark_attendance(rfid_tag)
    
    if result:
        print("\nTest successful!")
    
if __name__ == "__main__":
    main()

```
