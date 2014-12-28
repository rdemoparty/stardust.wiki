Various tools that help us share, keep track of, discuss ideas and then make them happen.

* [[Pencil Project|http://pencil.evolus.vn/]] - Pencil is built for the purpose of providing a free and open-source GUI prototyping tool that people can easily install and use to create mockups in popular desktop platforms.

* [[join.me|https://www.join.me]] - Instant screen sharing with powerful meeting tools and unlimited audio. 

####Convert all mp3 files in this folder in 2 channel, 22050 samplerate ogg files
```
for i in *.mp3 ; do 
    ffmpeg -i "$i" -acodec libvorbis -ac 2 -ar 22050  $(basename "$i" .mp3).ogg 
done
```

####Convert all wav files in this folder in 2 channel, 22050 samplerate ogg files
```
for i in *.wav ; do 
    ffmpeg -i "$i" -acodec libvorbis -ac 2 -ar 22050  $(basename "$i" .wav).ogg 
done
```