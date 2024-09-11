# How To Test streams
In /LSL_streams_test/python you can find some testers. You have two options to run the testers:
- Run the Python scripts (you will need to have python3 installed and the project dependencies)
- Run the exe file on windows

All test streams are using the system clock for every LSL stream data sample, so multiple signals should be already lockek in the same timeline for a postprocess or recording.

## single_vector3_test
![image](https://github.com/user-attachments/assets/5767076f-fedc-42ad-b579-6a0879ee622d)

This is a test putting in LSL stream network a vector3

Before clicking on start you can configure the stream name, the stream id, samples per second and the amplitude and frecuency of the signal

## multiple_vector3_test
![image](https://github.com/user-attachments/assets/e2d74159-d56e-43d8-9611-00497a615012)

This test is creating 6 vector3 streams with the same seoindal signal but different amplitudes. 
- "player_head_position": with 1000 amplitude, representing the absolute 3d position in the world of the player head.
- "player_head_rotation" with 180 amplitude, representing the absolute 3d rotation in the world of the player head.
- "avatar_head_position": with 1000 amplitude, representing the absolute 3d position in the world of the avatar head.
- "avatar_head_rotation" with 180 amplitude, representing the absolute 3d rotation in the world of the avatar head.
- "head_gaze_collision_position": with 1000 amplitude, representing the absolute 3d position in the world of the collision of the head gaze.
- "eyes_gaze_collision_position": with 1000 amplitude, representing the absolute 3d position in the world of the collision of the eyes gaze.
