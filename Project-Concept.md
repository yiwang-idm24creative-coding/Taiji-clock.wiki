**Define the transformation of time regulation based on the keys of the audio**

**Visual combined Taiji**

1. Background:Taiji
* Draw a Taiji as the background
* Rotation by 6 degrees per minute: The Taiji diagram rotates 6 degrees every minute, based on the current minute, creating a dynamic effect.
2. Music playback
* User clicks to play music: When the user clicks the play button, the program will play a corresponding note based on the current hour. For example, if it’s 7 o'clock, the note B4 will be played.
* Mapping pitch, volume, and playback speed:
    * Pitch mapped to hour: Map the 24 hours of the day to different notes, forming a C major scale where each hour corresponds to a specific note.
    * Volume mapped to minutes: Map the minutes (0 to 59) to the volume range (0.2 to 1). For instance, the volume is higher during the day and lower at night.
    * Playback speed mapped to seconds: Map the seconds (0 to 59) to the playback speed range (0.5 to 2).
3. Generating circles
* Generate circles based on the current hour: Each time the hour changes, a corresponding number of circles (1 to 24) are generated.
* Falling effect for circles:
    * The starting position of the circles is random, but they will eventually distribute around the outer edge of the Taiji diagram. Each circle corresponds to an hour.
    * The falling speed and position of the circles are mapped to the current minute: the speed range is 1 to 20.
    * The horizontal movement speed of the circles is also based on the current minute, ranging from 1 to 20.
    * The "breathing effect" (size fluctuation) of the circles will also be adjusted based on the current second, with their diameter changing between 1 and 40.
4. Time change detection
* Real-time detection of hour changes: The program continuously monitors the current hour, and if it changes, new circles are generated, and a new note is played, while the music playback continues.
5. Particle animation
* Generate particles: 500 particles are generated on the canvas, simulating the effect of a cosmic nebula moving laterally. These particles move randomly across the canvas, creating a flowing visual effect.

Initial Idea:
https://github.com/user-attachments/assets/10c053ac-e495-4516-bd24-aebc49e645c1

Combine with Taiji and Particles:

reference :

1.[keys major key of music](https://www.musicca.com/keys#:~:text=A%20key%20is%20a%20group,change%20key%20along%20the%20way.)

2.[music note to frequency](https://mixbutton.com/mixing-articles/music-note-to-frequency-chart/)

3.[load sound](https://p5js.org/reference/p5/loadSound/)

4.[oscillator in p5js](https://p5js.org/tutorials/simple-melody-app/)

5.[map time value](https://p5js.org/reference/p5/map/)

6.[Draw Taiji](https://blog.csdn.net/m0_73505782/article/details/132838033)

7.[Generate particles](https://download.csdn.net/download/weixin_40090511/87953783?ops_request_misc=%25257B%252522request%25255Fid%252522%25253A%2525223118E425-3A21-4FD0-A742-F9FD0654FEB7%252522%25252C%252522scm%252522%25253A%25252220140713.130102334.pc%25255Fall.%252522%25257D&request_id=3118E425-3A21-4FD0-A742-F9FD0654FEB7&biz_id=1&utm_medium=distribute.pc_search_result.none-task-download-2~all~first_rank_ecpm_v1~rank_v31_ecpm-5-87953783-null-null.142%5Ev100%5Epc_search_result_base3&utm_term=%25E9%25A3%2598%25E6%25B5%25AE%25E7%25B2%2592%25E5%25AD%2590&spm=1018.2226.3001.4187.6)