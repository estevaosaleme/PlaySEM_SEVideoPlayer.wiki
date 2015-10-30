**Welcome to the PlaySEM SE Video Player wiki!**

SE Video Player is multi-platform tool for video playback and input of sensory effects metadata (MPEG-V format). If the video does not have SEM associated and/or the [PlaySEM SE Renderer](https://github.com/estevaosaleme/PlaySEM_SERenderer/wiki) devices are not available, the SE Video Player behaves like a traditional video player. Together of the SE Renderer, is capable of simulating and rendering sensory effects in real world.

Demo videos are available at: https://youtu.be/aka4jBZcoKk (Full PlaySEM) and http://youtu.be/a5QPsB2zKpk (SE Renderer with Interactive application)

Related paper: http://dx.doi.org/10.1145/2820426.2820450

**PlaySEM SE Video Player**
![PlaySEM SE Video Player 1.0](https://github.com/estevaosaleme/PlaySEM_SEVideoPlayer/blob/master/docs/PlaySEM_SEVideoPlayer.png)<br />
[Click here](https://github.com/estevaosaleme/PlaySEM_SEVideoPlayer/wiki/Screenshots) to see other screenshots.

**PlaySEM Architecture**
![PlaySEM Architecture](https://github.com/estevaosaleme/PlaySEM_SEVideoPlayer/blob/master/docs/PlaySEM_conceptual_architecture.png)

**Pre-requisites:**
* Java 1.7 or greater (http://www.java.com/en/download)
* VLC Media Player 2.1.3 or greater (http://www.videolan.org/vlc/)

**Running: (before, must be set config.properties)**
* [Download](https://github.com/estevaosaleme/PlaySEM_SEVideoPlayer/releases) last release
* Uncompress PlaySEM_SEVideoPlayer_< version >.zip
* `java -jar PlaySEM_SEVideoPlayer.jar`

**Configuration (config.properties):**<br />
`### PlaySEM SE Video Player - Settings`<br />
`# Defines VLC directory.`<br />
`vlc_path=C\:\\Program Files\\VideoLAN\\VLC`<br />
`# LINUX`<br />
`# vlc_path=/usr/bin/vlc`<br />
`# Setting theme for user interface (optional NimROD Look & Feel).`<br />
`theme_path=my.theme`<br />
***
Visit **PlaySEM SE Renderer** wiki at: https://github.com/estevaosaleme/PlaySEM_SERenderer/wiki<br />
Please report an application crash (or bug) via [issue tracker](https://github.com/estevaosaleme/PlaySEM_SEVideoPlayer/issues).