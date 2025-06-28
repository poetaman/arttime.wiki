macOS recently (2025) made enabling notifications for commandline applications more non-intuitive. This page details a one time change you need to do to enable notifications for commandline applications like arttime. Screenshots are shown at the bottom of the page to accompany the steps mentioned below.

Step 1/2:
- Launch in-built application "Script Editor"
- Paste the following one line script in the editor:
    - ``display notification "Hello, World!"``
- Press |> run button to "Run the Script", you would see a notification

Step 2/2:
- Launch System Settings
- Select Notifications
- Scroll down and select Script Editor
- Enable "Allow notifications"
- Choose style as "Alerts"
   
You are all set and can close Script Editor without saving the document and System Settings as well!

--------

Script Editor window (Step 1/2):

<img width="567" alt="script_editor_window" src="https://github.com/user-attachments/assets/d318de40-0858-4ccc-9ffa-1fbee17bba22" />

Notifications selected in System Settings (Step 2/2):

<img width="712" alt="notifications" src="https://github.com/user-attachments/assets/a62f6747-516b-4f8e-868c-f9cc599d54d1" />

Script Editor selected in Notifications (Step 2/2):

<img width="712" alt="notifications_script_editor" src="https://github.com/user-attachments/assets/b7fc482c-057d-4835-8de5-e4f6266f7385" />