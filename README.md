# Ex04 Time Table
# Date:22.11.2026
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
```
<html>
    <head>
        <title>student time table</title>
    </head>
    <body>
        <img align="center" src="/static/logo.png" width="600"
        <h1 align="center"><b>SLOT TIMETABLE-ADHAVAN E (26012140) </b></h1>
         <table border="1" align="center" cellpadding="8" cellspacing="2">
           <tr bgcolor="#4B0082" style="color:white;">
              <th>Time</th>
              <th>Monday</th>
              <th>Tuesday</th>
              <th>wednesday</th>
              <th>Thursday</th>
              <th>Friday</th>
              <th>Saturday</th>
           </tr>
           <tr bgcolor="#DCEAF7">
              <td bgcolor="#4B0082" style="color:white;">8:00-9:30 a.m</td>
              <td>CE</td>
              <td>CDS</td>
              <td>CE</td>
              <td>python</td>
              <td>FREE</td>
              <td>FREE</td>
           </tr>
           <tr bgcolor="#DCEAF7">
              <td bgcolor="#4B0082" style="color:white;">9:45-11:14 a.m</td>
              <td>python</td>
              <td>web</td>
              <td>FREE</td>
              <td>CA</td>
              <td>web</td>
              <td>FREE</td>
           </tr>
           <tr bgcolor="#DCEAF7">
            <td bgcolor="#4B0082" style="color: white;">11:30-12:15 p.m</td>
            <th colspan="3">Mentor meet </th>
            <td>free slot</td>
            <th colspan="2">Mentor meet</th>
           </tr>
           <tr bgcolor="#DCEAF7">
            <td bgcolor="#4B0082" style="color:white;">12:15-1:00 p.m</td>
            <th colspan="6">Lunch</th>
           </tr>
           <tr bgcolor="#DCEAF7">
               <td bgcolor="#4B0082" style="color:white;">1:15-2:45 p.m</td>
               <td>web</td>
               <td>free slot</td>
               <td>free slot</td>
               <td>calculus</td>
               <td>free slot</td>
               <td>CDS</td>
           </tr>
           <tr bgcolor="#DCEAF7" >
               <td bgcolor="#4B0082" style="color:white;">3:00-4:30 p.m</td>
               <td>free slot</td>
               <td>python</td>
               <td>EDM</td>
               <td>EDM</td>
               <td>BEEE</td>
               <td>free slot</td>
            </tr>   
        </table><br><br>
        
        
        <table border="1" align="center" cellpadding="10" cellspacing="0">
            <tr>
                <th>S.No</th>
                <th>Subject Code</th>
                <th>Subject Name</th>
            </tr>
            <tr>
                <td>1</td>
                <td>19EN101</td>
                <td>Communicative English (CE)</td>
            </tr>
            <tr>
                <td>2</td>
                <td>19AI301</td>
                <td>Pyrhon Programming (python)</td>
            </tr>
            <tr>
                <td>3</td>
                <td>19AI414</td>
                <td>Fundementals of web application development (web)</td>
            </tr>
            <tr>
                <td>4</td>
                <td>19CS305</td>
                <td>Computer Architecture</td>
            </tr>
            <tr>
                <td>5</td>
                <td>19AI302</td>
                <td>Engineering Designing and Modelling(EDM)</td>
            </tr>
            <tr>
                <td>6</td>
                <td>19MA201</td>
                <td>Calculus and Matrix Algebra (calculus)</td>
            </tr>
            <tr>
                <td>7</td>
                <td>19EE305</td>
                <td>Basic Electrical,Electronic and Measurement Engineering (BEEE)</td>
            </tr>
            <tr>
                <td>8</td>
                <td>19EY708</td>
                <td>Career Development skills (cds)</td>
            </tr>
        </table>    
    </body>
</html>
```
# OUTPUT
![alt text](<Screenshot (30).png>)
# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
