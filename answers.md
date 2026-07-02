answers.md

Checkpoint 1
What data type is each value in assistant-profile.json?
student_name: string
grade_level: number
favorite_subject: string
uses_voice_mode: boolean
daily_study_minutes: number

Checkpoint 2
Did jq change the meaning of the JSON?
NO, it stays the same

What did jq change?
It makes it more human readable and neater

Why is pretty-printed JSON easier for humans to read?
It makes more sense in our heads and its neater

Checkpoint 3
Why might an API send compact JSON instead of pretty JSON?
Efficiency
Is compact JSON different data, or just different formatting?
Different formatting
Which version would you rather debug: pretty or compact?
Pretty- easier to read

Checkpoint 4
What does [0] mean?
first item
Why is the first item not [1]?
it is 0 not 1 
What command would show the second favorite tool?
jq '.favorite_tools[1]' assistant-profile.json

Checkpoint 5
What is the difference between jq .student_name and jq -r .student_name?
without the -r it is valid and with it is raw
Why might raw output be useful in a shell script?
other ones don't know how to hand JSON format

Checkpoint 6
What does nesting mean in JSON?
put object in object
Why does .preferences.response_style need two names separated by a dot?
so it looks at everything
What command would extract only max_answer_length?
jq '.preferences.max_answer_length' assistant-profile.json

cp assistant-profile.json broken.json
jq . broken.json

Checkpoint 7
Which mistake gave you the clearest error message?
the true one
Which mistake gave you the most confusing error message?
closing brace
Why do computers reject JSON that humans can still sort of understand?
rely on strict rules

Checkpoint 8
What does your robot JSON describe?
It describes the current operational status, environment metrics, and current activity tracking of an autonomous laboratory robot (Model ROB-742X).
Which fields are strings?
The fields that store plain text wrapped in quotes are strings:

robot_id

room

last_command_received
Which fields are numbers?
The text entries inside the "active_tasks" array.
The fields storing numerical values (without quotes) are numbers:

battery_percentage

floor

 x and y

temperature_celsius

Which fields are booleans?
is_online
proximity_alert
Where did you use an array?
active_tasks
Where did you use nesting?
current_location
sensor_readings
Which file is easier to read: robot-status.json, robot-status-pretty.json, or robot-status-compact.json?
pretty json
Which file looks most like what might be sent across a network?
compact json
