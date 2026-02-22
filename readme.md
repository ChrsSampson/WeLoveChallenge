## We Love A Challenge #forlove #welovechallenge

## Frontend

bun
react
tailwindCSS
framer

## Backend

Python
Flask
SQLAlchemy

## Auth

JWT
Resend? - for emails

## Database

SQLite (development)
postges for the big one

## Models

    Users
        first
        last
        password* (hashed)
        email*

    Join (users >---< challeges)

    Challenges
        description/title
        start: dateTime
        end: dateTime
        avatar/gamepiece

    Join (Challenge ---< Tasks)

    Tasks
        day(s) of week task is to be done;
        status: due/complete;
        friend(s) status: due/complete;


    Relationships:
    One user can have multiple challenges
    One challenge can have multiple users
    One Challenge can have multiple Tasks

## Ops

    Nginx
    certbot

## MVP:

    -User can create or delete an account.
    -Users login to individual sessions/dashboards.
    -Users can connect with other users through shared "challenges"

    -Challenges contain a calendar-like "game board" to track tasks due/completed
    -Users in a shared Challenge can view and track their own progress/status for each day of the chanllenge
        -View friend's progress/task status as well
    -Ability to mark a task as "done"
    -Gain "points" for completing tasks and progressing through the challenge
    -Users receive reminders for tasks
    -User can spend "points" on avatar rewards
