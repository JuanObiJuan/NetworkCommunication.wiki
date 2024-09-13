In the folder Audio Reocrders we have two scripts for testing audio recording remotely controlled by udp packets.

## Audio Recorder Sender
![image](https://github.com/user-attachments/assets/1da4988b-4719-434c-8e24-217860d682e6)

The sender is sending a udp package with a start signal and the filename to record.

The final filename sent to the receiver starts with the filename input field, but follows with the date and time 

"inputfieldname_2024_09_13_153700" to avoid overlapping files with the same name but also to include the starting timestamp in the filename.

When the record signal has been sent the script will blink in green during the recording.

![image](https://github.com/user-attachments/assets/3656976f-e58e-4ee1-ba98-a1f9097184d6)

## Audio Recorder Receiver

This audio recorder will record using the system default mic input. First You have to select a folder where the files will be recorded. After that you can listen to the udp packet waiting for the start signal and the filename. 

![image](https://github.com/user-attachments/assets/609c63b2-a681-4dbb-be11-c80cb4db4888)

After having a valid recording folder (green) and listening to the udp signal (green)

![image](https://github.com/user-attachments/assets/be729f9d-76a9-483d-b495-dffd0e4736d0)

When the sender send the signal the receiver will flash in green indicating that a file is being recorded.

![image](https://github.com/user-attachments/assets/eef9fb26-18df-44d2-8a9f-74f3fd732a21)


