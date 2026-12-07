<h1 data-lfile-container="8681db97-0912-4407-86d1-e3364a51a1d4" data-lfile-clip="27959422712f776fdee1b51f4a8a72cf" data-pm-slice="1 1 []">From Camera to Insight: An RTSP Video + AI Vision Pipeline</h1><p><em>A beginner-friendly guide to how a video stream becomes boxes, labels and decisions</em></p><h2>1. The big picture</h2><p>A camera does not send us pictures the way a phone gallery stores photos. It sends a continuous, heavily compressed stream of data. Our job is to turn that stream back into pictures, then turn pictures into answers such as 'there are 14 people and 1 car in this scene'.</p><p>Here is the whole journey in one line:</p><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code>Camera -&gt; RTSP stream -&gt; Decode -&gt; Raw frame (NV12) -&gt; Convert to RGB -&gt; Resize and normalize -&gt; AI model -&gt; Raw predictions -&gt; Clean up (NMS) -&gt; Boxes + labels -&gt; Validate -&gt; Act on results</code></pre><p>We can group those steps into four stages:</p>
Stage | Question it answers | Steps
-- | -- | --
Ingest | How do we get the video? | RTSP, decoding
Prepare | How do we make a frame the AI can read? | Color conversion, resize, normalize
Understand | What is in the picture? | Model inference, boxes, features
Trust | Is it right, and is it fast enough? | Speed measurement, validation

<p>Throughout this guide we use one example frame: a busy street corner seen from above, with pedestrians, a car, cyclists and a hot dog cart. Imagine this frame arriving from a camera, and follow it through every step.</p>

The NV12 column assumes 8-bit NV12, with tightly packed rows. 8-bit means each Y, U, or V sample uses one byte.

For each 2 × 2 block of four pixels, NV12 stores four Y bytes (one per pixel) and two shared color bytes (one U and one V). That’s 6 bytes for 4 pixels, or 1.5 bytes per pixel.

So a decoded 4K UHD frame in 8-bit NV12 takes 3,840 × 2,160 × 1.5 = 12,441,600 bytes, or 12.44 MB. The RGB column uses a separate format with one byte each for R, G, and B at every pixel.

Resolution | Pixel dimensions | NV12 per frame | RGB per frame
-- | -- | -- | --
1080p | 1,920 × 1,080 | 3.11 MB | 6.22 MB
2K (DCI) | 2,048 × 1,080 | 3.32 MB | 6.64 MB
1440p (QHD, often called “2K”) | 2,560 × 1,440 | 5.53 MB | 11.06 MB
4K UHD | 3,840 × 2,160 | 12.44 MB | 24.88 MB
8K UHD | 7,680 × 4,320 | 49.77 MB | 99.53 MB

<h2><span>Step 1: Receiving the stream with RTSP</h2></span>
What RTSP is
RTSP (Real Time Streaming Protocol) is like a remote control for a video source. It lets us say 'describe the stream', 'start playing', 'pause' and 'stop'. A typical address looks like this:
rtsp://192.168.1.20:554/stream1
That reads as: use the RTSP protocol, connect to the camera at this IP address, on port 554, and ask for the stream called stream1.
Control and data travel separately
RTSP itself only carries the commands. The actual video travels in a second channel called RTP (Real-time Transport Protocol), cut into small packets. A simple analogy: RTSP is the phone call where you ask the pizza place to start delivering, and RTP is the delivery driver bringing the pizza in many small boxes.
The usual conversation is:
1.  DESCRIBE: the camera tells us what it offers (video codec, resolution, frame rate).
2.  SETUP: we agree how the data will travel (over UDP for speed, or over TCP for reliability).
3.  PLAY: packets start flowing.
4.  TEARDOWN: we hang up.
Why packets can go wrong
Over UDP, packets can arrive late, out of order, or not at all. A missing packet shows up as a smeared or blocky patch in the picture. Over TCP nothing is lost, but delay can build up. Knowing this helps when students ask 'why does my video glitch?'. It is usually the network, not the AI.

<h2><span>Step 2: Decoding compressed video</h2></span>
Why video is compressed
A single uncompressed 1080p frame in 8-bit NV12 is about 3.11 MB. At 25 frames per second, one camera would send about 78 MB every second, or 622 Mb/s before network overhead. Cameras use codecs such as H.264 or H.265 (HEVC) to reduce the amount of data they send.
How compression works
Imagine a person walking past a wall. The wall stays mostly the same, and the person moves a little between frames. The encoder can tell the decoder to reuse part of a reference picture, shift it to match the movement, and apply a correction. It can also compress details using information within the current picture. picture.iczhiku.com
Frame type	What it uses
I-frame	Information within the picture itself. With the stream settings available, the decoder can rebuild it without another picture. Think of it as a compressed photograph.
P-frame	A reference picture the decoder already has. For a predicted block, the encoder can send where to copy from and how to correct it.
B-frame	Can combine two predictions for a block, often using pictures from before and after it in playback order.


How the camera decides when to send a new I-frame
The camera’s encoder makes the decision. The decoder reads the instructions included in the stream.
- On a schedule. At 25 frames per second, a keyframe interval of 50 frames gives you a new keyframe every two seconds, even if the wall stays exactly the same.
- When the picture changes suddenly. If the camera swings from the wall to a parking lot, the old picture becomes a poor starting point. An encoder with scene-change detection can insert a new I-frame ahead of schedule. A person walking past the wall usually leaves enough of the picture unchanged for prediction to work. The exact behavior depends on the encoder settings. docs.amd.com
A GOP (Group of Pictures) is a group of coded pictures, often illustrated as I → P → P → P. When a viewer joins a live H.264 stream, the receiver typically needs the stream settings and a clean starting picture, commonly an IDR frame. An IDR lets the decoder start without references from before it. In our two-second example, a viewer who joins just after an IDR may wait almost two seconds for the next scheduled one. www.rfc-editor.org
What the decoder does
In our camera example, RTSP sets up the stream, and RTP packets carry the compressed video. The receiver assembles the coded picture data from those packets. The decoder then uses that data and any required reference pictures to rebuild each frame and output raw pixels, such as NV12. Decoding can run on the CPU or on a dedicated video decoder built into a GPU or other chip. www.rfc-editor.org
- Lossy compression discards some image information to save data. The decoder reconstructs an approximation of the original pixels.
- Compression artifacts are visible side effects such as blockiness or smeared detail around fast motion. Missing network packets can also cause visible glitches.
For the one frame we’re following, decoding ends when we have a raw pixel grid in memory. Resizing that picture and converting it to RGB for the AI model happen during preprocessing.

<h2><span>Step 3. The raw frame and why it is often NV12</span></h2><p><span>The decoder reconstructs a picture and puts its pixel data in memory. </span><strong><span>NV12 is a common output format for hardware decoders.</span></strong><span> It stores one brightness value for every pixel and one pair of color values for every </span><strong><span>2 × 2 block</span></strong><span>. Our example clip was reported as </span><code dir="ltr">yuv420p</code><span>. Both formats use the same 4:2:0 sampling, and the difference is how they arrange the color bytes. </span><span><a href="https://www.ffmpeg.org/doxygen/trunk/pixfmt_8h.html?utm_source=chatgpt.com"><span><span><span></span><span>ffmpeg.org</span></span></span></a></span></p><h3><span>1. Y holds brightness detail. U and V hold color detail.</span></h3><p><span>Digital video typically uses </span><strong><span>Y′CbCr</span></strong><span>, often called </span><strong><span>YUV</span></strong><span> in software. The </span><strong><span>Y</span></strong><span> component is </span><em><span>luma</span></em><span>, which you can think of as the grayscale image. </span><strong><span>U</span></strong><span> and </span><strong><span>V</span></strong><span> are shorthand for </span><em><span>chroma</span></em><span>, roughly the blue-difference and red-difference signals. They describe how the color differs from the luma. </span><span><a href="https://learn.microsoft.com/en-us/windows/win32/medfound/recommended-8-bit-yuv-formats-for-video-rendering?utm_source=chatgpt.com"><span><span><span></span><span>Microsoft Learn</span></span></span></a></span></p><p><span>We generally see fine brightness detail more readily than fine color detail. So video can keep luma at full resolution and store chroma on a smaller grid. This is called </span><strong><span>chroma subsampling</span></strong><span>. Think of dark lettering on a colored sign. The luma can still carry the sharp outline of the letters even when the color is sampled more sparsely. </span><span><a href="https://learn.microsoft.com/en-us/windows/win32/medfound/recommended-8-bit-yuv-formats-for-video-rendering?utm_source=chatgpt.com"><span><span><span></span><span>Microsoft Learn</span></span></span></a></span></p><h3><span>2. How </span><code dir="ltr">4:2:0</code><span> becomes a 2 × 2 block</span></h3><p><span>Start with a reference grid </span><strong><span>four pixels wide and two rows tall</span></strong><span>. In this diagram, each colored tile represents </span><strong><span>one U value and one V value</span></strong><span>.</span></p><p><span></span></p><div><div><div>
Number in 4:2:0 | How to read it
-- | --
4 | The reference width is four pixels. Both rows have four Y values, giving eight Y values in total.
2 | There are two chroma sample positions across the four columns. Each position has a U and a V value, so each pair covers two columns.
0 | The second luma row gets zero additional chroma pairs. The same two pairs represent color for both rows.

</div></div></div><p><span>The UV plane has </span><strong><span>678 pairs per row</span></strong><span>, so each tightly packed UV row occupies </span><strong><span>1,356 bytes</span></strong><span>, the same byte width as a Y row. There are </span><strong><span>395 UV rows</span></strong><span>, half the number of Y rows. Hardware buffers can add padding. In that case, use the reported </span><strong><span>stride</span></strong><span>, the number of bytes from the start of one row to the start of the next, when reading the buffer. </span><span><a href="https://learn.microsoft.com/en-us/windows/win32/medfound/recommended-8-bit-yuv-formats-for-video-rendering?utm_source=chatgpt.com"><span><span><span></span><span>Microsoft Learn</span></span></span></a></span></p><p><span>A bare </span><code dir="ltr">.yuv</code><span> dump contains sample bytes without a header describing the image. To open a tightly packed dump of this frame, tell the viewer </span><strong><span>1,356 × 790, NV12</span></strong><span>. When we prepare the image for the AI model, we use the lower-resolution chroma grid to reconstruct color at each pixel, convert to </span><strong><span>RGB</span></strong><span>, and resize and pad the image to the model’s input dimensions.</span></p>Step 3. The raw frame and why it is often NV12
The decoder reconstructs a picture and puts its pixel data in memory. NV12 is a common output format for hardware decoders. It stores one brightness value for every pixel and one pair of color values for every 2 × 2 block. Our example clip was reported as yuv420p. Both formats use the same 4:2:0 sampling, and the difference is how they arrange the color bytes. [ffmpeg.org](https://www.ffmpeg.org/doxygen/trunk/pixfmt_8h.html?utm_source=chatgpt.com)
1. Y holds brightness detail. U and V hold color detail.
Digital video typically uses Y′CbCr, often called YUV in software. The Y component is luma, which you can think of as the grayscale image. U and V are shorthand for chroma, roughly the blue-difference and red-difference signals. They describe how the color differs from the luma. [Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/medfound/recommended-8-bit-yuv-formats-for-video-rendering?utm_source=chatgpt.com)

We generally see fine brightness detail more readily than fine color detail. So video can keep luma at full resolution and store chroma on a smaller grid. This is called chroma subsampling. Think of dark lettering on a colored sign. The luma can still carry the sharp outline of the letters even when the color is sampled more sparsely. [Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/medfound/recommended-8-bit-yuv-formats-for-video-rendering?utm_source=chatgpt.com)
2. How 4:2:0 becomes a 2 × 2 block
Start with a reference grid four pixels wide and two rows tall. In this diagram, each colored tile represents one U value and one V value.

<img width="1000" height="490" alt="image" src="https://github.com/user-attachments/assets/ebb7f9a7-2cee-4484-abcb-4aba5e451355" />


Number in 4:2:0	How to read it
4	The reference width is four pixels. Both rows have four Y values, giving eight Y values in total.
2	There are two chroma sample positions across the four columns. Each position has a U and a V value, so each pair covers two columns.
0	The second luma row gets zero additional chroma pairs. The same two pairs represent color for both rows.


Each pair therefore covers two columns × two rows. The 0 tells you how many additional samples are stored for the second row. The exact position of a chroma sample relative to the luma grid is a separate property called chroma siting. [Pixel Format Naming Convention |](https://www.emva.org/wp-content/uploads/GenICam_PFNC_2_1.pdf?utm_source=chatgpt.com#page=52)
Sampling	U/V pairs for eight pixels	Area represented by each pair	Bytes for eight pixels at 8 bits per sample
4:4:4	8	1 × 1	8 Y + 8 U + 8 V = 24
4:2:2	4	2 × 1	8 Y + 4 U + 4 V = 16
4:2:0	2	2 × 2	8 Y + 2 U + 2 V = 12


That’s where the 50% savings come from. At the same 8-bit precision, 4:2:0 uses half the raw bytes of 4:4:4, before any H.264 or H.265 compression. Each 2 × 2 block takes four Y bytes plus two chroma bytes, giving 6 ÷ 4 = 1.5 bytes per pixel. Halving both axes gives the same sampling density horizontally and vertically. It also scales neatly with even-sized codec blocks. For example, a 16 × 16 luma region corresponds to an 8 × 8 grid for each chroma component. [Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/medfound/recommended-8-bit-yuv-formats-for-video-rendering?utm_source=chatgpt.com)
3. YUV420p and NV12 arrange the same samples differently
Imagine taking one decoded frame and writing it in both formats. You can keep every Y, U, and V value identical and just rearrange the bytes. Both formats start with a full-resolution Y plane. The difference is what follows it. [ffmpeg.org](https://www.ffmpeg.org/doxygen/trunk/pixfmt_8h.html?utm_source=chatgpt.com)
Attribute	YUV420p / I420	NV12
Plane structure	Three planes, Y, U, V	Two planes, Y and UV
Byte order	All Y bytes, then U₀ U₁ U₂ …, then V₀ V₁ V₂ …	All Y bytes, then U₀ V₀ U₁ V₁ U₂ V₂ …
Reading one U/V pair	Read the corresponding position in each of the two chroma planes	Read two adjacent bytes in the UV plane
Where you may see it	Planar frames in software video pipelines	A common format for hardware video surfaces
Raw size at 8 bits	1.5 bytes per pixel	1.5 bytes per pixel


NV12 places each U and V pair next to each other, which is convenient for hardware that processes the pair together. YV12 is another three-plane format, with the order Y, V, U. These layouts change where you find the samples in memory. The number of samples stays the same. [Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/medfound/recommended-8-bit-yuv-formats-for-video-rendering?utm_source=chatgpt.com)
4. Where the chroma sample sits
The colored tiles in the diagram show the area a sample represents. Chroma siting tells a scaler or color converter where that sample is positioned relative to the four Y samples. If the top-left Y sample is at (0, 0), then the four Y samples lie at (0, 0), (1, 0), (0, 1), and (1, 1).
Siting	U/V position in that grid	Where you may encounter it
Centered	(0.5, 0.5), between all four Y samples	Common in JPEG and MPEG-1 4:2:0
Left-sited	(0, 0.5), aligned with the left column and between the rows	Common in MPEG-2 4:2:0 and the default for H.264 4:2:0
Top-left co-sited	(0, 0), aligned with the top-left Y sample	Used in some formats and workflows


NV12 tells you the byte layout. For accurate conversion, use the chroma location signaled by the stream or specified by the pipeline. A label such as BT.2020, UHD, or HDR by itself is insufficient to determine sample location. If a scaler assumes the wrong position, a sharp color edge can appear slightly shifted or fringed. [ffmpeg.org](https://www.ffmpeg.org/doxygen/trunk/pixfmt_8h.html?utm_source=chatgpt.com)
5. Count the bytes in our 1,356 × 790 frame
NV12 plane	Calculation	Size
Y	1,356 × 790 × 1 byte	1,071,240 bytes
UV	678 × 395 U/V pairs × 2 bytes	535,620 bytes
Total	1,356 × 790 × 1.5	1,606,860 bytes


The UV plane has 678 pairs per row, so each tightly packed UV row occupies 1,356 bytes, the same byte width as a Y row. There are 395 UV rows, half the number of Y rows. Hardware buffers can add padding. In that case, use the reported stride, the number of bytes from the start of one row to the start of the next, when reading the buffer. [Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/medfound/recommended-8-bit-yuv-formats-for-video-rendering?utm_source=chatgpt.com)

A bare .yuv dump contains sample bytes without a header describing the image. To open a tightly packed dump of this frame, tell the viewer 1,356 × 790, NV12. When we prepare the image for the AI model, we use the lower-resolution chroma grid to reconstruct color at each pixel, convert to RGB, and resize and pad the image to the model’s input dimensions.