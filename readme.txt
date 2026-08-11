# Exam Result Portal — Testing Guide

## How to Test Locally

Make sure these three files are in the same folder:

```text
exam-results/
├── index.html
├── admin.html
└── results.json
```

Open a terminal in the project folder and run:

```bash
python3 -m http.server 8000
```

Then open:

**Student Portal:**
http://localhost:8000/

**Teacher/Admin Panel:**
http://localhost:8000/admin.html

**Stop the server:**
Press `Ctrl + C` in the terminal.

---

## Student Testing

Use any of the following demo accounts:

| Registration No. | Password   |
| ---------------- | ---------- |
| `STU1001`        | `STU@1001` |
| `STU1002`        | `STU@1002` |
| `STU1003`        | `STU@1003` |
| `STU1004`        | `STU@1004` |
| `STU1005`        | `STU@1005` |
| `STU1006`        | `STU@1006` |
| `STU1007`        | `STU@1007` |
| `STU1008`        | `STU@1008` |
| `STU1009`        | `STU@1009` |
| `STU1010`        | `STU@1010` |

Enter the registration number and password on the Student Portal.

The student will see:

* Student name
* Registration number
* Marks for all 6 subjects
* Total marks
* Percentage

---

## Teacher/Admin Testing

Open:

```text
http://localhost:8000/admin.html
```

From the Teacher Result Manager you can:

* Add a new student
* Enter registration number
* Set a password
* Enter marks for 6 subjects
* Edit an existing student
* Delete a student
* Search students
* Import an existing `results.json`
* Export the updated `results.json`

### Updating Results

1. Open `admin.html`.
2. If you already have existing results, click **Import results.json**.
3. Add or edit students and marks.
4. Click **Download results.json**.
5. Replace the old `results.json` with the downloaded file.
6. Refresh the Student Portal.

The `index.html` file does not need to be changed when marks are updated.

---

## Important

This project currently uses a client-side JSON file for demonstration and testing.

The student passwords and marks are stored in `results.json`, so this version **should not be used for real examination results or confidential student information** without adding proper server-side authentication and database storage.
