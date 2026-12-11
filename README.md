# Ex04 Time Table
# Date:
# AIM
To write a html webpage page to display your slot timetable.

# ALGORITHM
## STEP 1
Create a Django-admin Interface.

## STEP 2
Create a static folder and inert HTML code.

## STEP 3
Create a simple table using `<table>` tag in html.

## STEP 4
Add header row using `<th>` tag.

## STEP 5
Add your timetable using `<td>` tag.

## STEP 6
Execute the program using runserver command.

# PROGRAM
<!DOCTYPE html>
<html>
<head>
    <title>My Slot Timetable</title>
    <style>
        body {
            font-family: Arial;
            background-color: lightblue;
            text-align: center;
        }

        h1 {
            color: darkblue;
        }

        table {
            width: 90%;
            margin: 30px auto;
            border-collapse: collapse;
            background-color: white;
        }

        th, td {
            border: 2px solid black;
            padding: 15px;
            text-align: center;
        }

        th {
            background-color: navy;
            color: white;
        }

        tr:nth-child(even) {
            background-color: #e6f2ff;
        }

        .break {
            background-color: #ffcc80;
            font-weight: bold;
        }
    </style>
</head>

<body>

    <h1>MY COLLEGE SLOT TIMETABLE</h1>

    <table>
        <tr>
            <th>Day / Time</th>
            <th>9:00 - 10:00</th>
            <th>10:00 - 11:00</th>
            <th>11:00 - 12:00</th>
            <th>12:00 - 1:00</th>
            <th>1:00 - 2:00</th>
            <th>2:00 - 3:00</th>
        </tr>

        <tr>
            <th>Monday</th>
            <td>Maths</td>
            <td>Python</td>
            <td>English</td>
            <td class="break">Lunch</td>
            <td>Physics</td>
            <td>Web Technology</td>
        </tr>

        <tr>
            <th>Tuesday</th>
            <td>Python</td>
            <td>Maths</td>
            <td>Physics</td>
            <td class="break">Lunch</td>
            <td>Java</td>
            <td>English</td>
        </tr>

        <tr>
            <th>Wednesday</th>
            <td>English</td>
            <td>Web Technology</td>
            <td>Maths</td>
            <td class="break">Lunch</td>
            <td>Python</td>
            <td>Lab</td>
        </tr>

        <tr>
            <th>Thursday</th>
            <td>Physics</td>
            <td>Java</td>
            <td>Python</td>
            <td class="break">Lunch</td>
            <td>Maths</td>
            <td>English</td>
        </tr>

        <tr>
            <th>Friday</th>
            <td>Web Technology</td>
            <td>Maths</td>
            <td>Java</td>
            <td class="break">Lunch</td>
            <td>Lab</td>
            <td>Lab</td>
        </tr>
    </table>

</body>
</html>

# OUTPUT
<img width="1881" height="552" alt="Screenshot 2026-12-11 233921" src="https://github.com/user-attachments/assets/2f308acc-8b39-4501-8ee0-8406e106490f" />

# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
