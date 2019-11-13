Welcome to the Scoping wiki!



Database Design:

we have the list of emails pre-set in database so that that particular examiners can only access the app.
Users table contains these values and we are using token to store tokens.

Score of each examiner for each team will be stored in an score table where email and team are the primary key.


API:
we used 4 apis one to send email if the email exists in the database.
other 3 is to set password,submit scores and get leaderboard.
