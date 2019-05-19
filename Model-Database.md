# ESRGAN Models

## Upscaling (RGB / Difuse Textures)

|Name|Author|Scale|Purpose|Iterations|Batch Size|HR Size|Epoch|Dataset Size|Dataset|Pretrained Model|
|----|------|-----|-------|----------|----------|-------|-----|------------|-------|----------------|
|[Manga109Attempt](http://www.mediafire.com/file/w3jujtm752hvdj1/Manga109Attempt.pth.zip/file)|kingdomakrillic|4|Manga|?|4|?|?|100|Manga109|RRDB_PSNR_x4|

**Description:** *Comming Soon?*

As LyonHrt said: 
> "I think it just has the right balance, a bit of paper grain some realism and bold colours it’s the closest your going to get to all purpose"

|Name|Author|Scale|Purpose|Iterations|Batch Size|HR Size|Epoch|Dataset Size|Dataset|Pretrained Model|
|----|------|-----|-------|----------|----------|-------|-----|------------|-------|----------------|
|[Falcon Fanart](https://drive.google.com/open?id=1bqyG9llxkJ6i6MJTaNUiSgSXtrlPi0d7)|LyonHrt|4|Manga|125,000|8|128|?|3393|Falcon Fanart|RRDB_PSNR_x4|

**Description:** Model using the fan artist falcoon dataset, similar to manga109 removes checkerboard/dithering has oil colour based shading with sharp lines.

|Name|Author|Scale|Purpose|Iterations|Batch Size|HR Size|Epoch|Dataset Size|Dataset|Pretrained Model|
|----|------|-----|-------|----------|----------|-------|-----|------------|-------|----------------|
|[Trixie](https://drive.google.com/file/d/1HIBRKFs7s-XhpN1p7rwAWcMTHwFRqn3n/view)|LyonHrt|4|Star Wars|275,000|8|192|87|19,814|?|None|

**Description:** To bring balance to the force...also to upscale character textures for starwars games, including the heroes, rebels, sith and imperial. Plus a few main aliens...Why called trixie? Because jar jars big adventure would be too long of a name...This also provides good uspcale for face textures for general purpose as well as basic starwars textures.

|Name|Author|Scale|Purpose|Iterations|Batch Size|HR Size|Epoch|Dataset Size|Dataset|Pretrained Model|
|----|------|-----|-------|----------|----------|-------|-----|------------|-------|----------------|
|[Face Focus](https://drive.google.com/open?id=19ICMKNuS4PbhmtA7Be9lUE6v8NHDDEzP)|LyonHrt|4|Face De-blur|275,000|8|192|455|4,157|Faces|RRDB_PSNR_x4|

**Description:** A face upscaler designed for slightly out of focus/blured images. Aimed at faces/hair, it can help improve other out of focused images.

|Name|Author|Scale|Purpose|Iterations|Batch Size|HR Size|Epoch|Dataset Size|Dataset|Pretrained Model|
|----|------|-----|-------|----------|----------|-------|-----|------------|-------|----------------|
|[Map](https://drive.google.com/open?id=1xPzqzTG5L6y5I0U3W0oQjexwGF5zfG32)|LyonHrt|4|Map / Old Paper with text|120,000|8|192|361|2311|Custom(Scans)|none|

**Description:** A map model. Trained on maps, old documents, papers and various styles of typefaces/fonts. Based on a dataset contributed by alsa64. [Sample](https://imgsli.com/MzMwNw)

|Name|Author|Scale|Purpose|Iterations|Batch Size|HR Size|Epoch|Dataset Size|Dataset|Pretrained Model|
|----|------|-----|-------|----------|----------|-------|-----|------------|-------|----------------|
|[Forest](https://drive.google.com/open?id=12fR-pWw6YL2ZbS6EDvrAeOVoQHWkWl5L)|LyonHrt|4|Wood / Leaves|160,000|8|192|590|2.2K|Custom(?)|none|

**Description:** Forest texture model focused on trees/leaves/bark and stone can be used for double upscaling for even more detail. [Sample](https://imgsli.com/MzI2Nw)

|Name|Author|Scale|Purpose|Iterations|Batch Size|HR Size|Epoch|Dataset Size|Dataset|Pretrained Model|
|----|------|-----|-------|----------|----------|-------|-----|------------|-------|----------------|
|[Comic Book](https://drive.google.com/open?id=1qjpxp8z4FGLZxieUDEVKd6FDum-8vpvJ)|LyonHrt|4|Comic / Drawings|115,000|8|128|592|1548|Custom (Spiderman)|none|

**Description:** A comic book model using still's from the film spiderman into the spiderverse, has a comic book crosshatch shading effect to the images. [Sample](https://cdn.discordapp.com/attachments/547950274313191425/564427623204388864/6de7c88f.png)

|Name|Author|Scale|Purpose|Iterations|Batch Size|HR Size|Epoch|Dataset Size|Dataset|Pretrained Model|
|----|------|-----|-------|----------|----------|-------|-----|------------|-------|----------------|
|[Ground](https://drive.google.com/file/d/1dGmhHUPmb3lO9buX_Bt2nq97Nk5MCTb4/view)|ZaphodBreeblebox|4|Ground Textures|305,000|?|128|?|?|Custom (Ground textures Google)|?|

**Description:** Model trained on various pictures of dirt and grass using Google's image search.

|Name|Author|Scale|Purpose|Iterations|Batch Size|HR Size|Epoch|Dataset Size|Dataset|Pretrained Model|
|----|------|-----|-------|----------|----------|-------|-----|------------|-------|----------------|
|[Misc](https://mega.nz/#!KmpAXaJb!MoWN4XArM9n1xZEyeyS9Tt9yQkYcDvbZIszHTNzfZlo)|alsa64|4|Surface Textures|220,000|32|128|338|20,797|Custom (Photos)|[Manga109Attempt](http://www.mediafire.com/file/w3jujtm752hvdj1/Manga109Attempt.pth.zip/file)|

**Description:** I wanted to try to make a model using box downscaling. The model works quite well so I am happy. Feel free to try it out.

|Name|Author|Scale|Purpose|Iterations|Batch Size|HR Size|Epoch|Dataset Size|Dataset|Pretrained Model|
|----|------|-----|-------|----------|----------|-------|-----|------------|-------|----------------|
|[Armory](https://mega.nz/#!bmBg2KaD!4BbOLPoY2dLbMywmrfPN4f0CvSU3D7aAFq_KbQPeJMo)|alsa64|4|Armor, Clothes and Weapons|80,000|26|128|2,600|800|Skyrim Mod textures|[Manga109Attempt](http://www.mediafire.com/file/w3jujtm752hvdj1/Manga109Attempt.pth.zip/file)|

**Description:** I wanted to try to make a model using box downscaling. The model works quite well so I am happy. Feel free to try it out.

|Name|Author|Scale|Purpose|Iterations|Batch Size|HR Size|Epoch|Dataset Size|Dataset|Pretrained Model|
|----|------|-----|-------|----------|----------|-------|-----|------------|-------|----------------|
|[Wood](https://drive.google.com/file/d/1waC7a63nh5qkrLQe95sMcN4HRpaqhD9r/view)|Laeris|4|Wood|75,000|?|?|?|?|?|?|

**Description:** *Comming Soon?*

|Name|Author|Scale|Purpose|Iterations|Batch Size|HR Size|Epoch|Dataset Size|Dataset|Pretrained Model|
|----|------|-----|-------|----------|----------|-------|-----|------------|-------|----------------|
|[Skyrim Diffuse](https://drive.google.com/file/d/1RjVWNUFtVyz4ykqu6Pm9wmO03pPEBGqg/view)|Deorder|4|Skyrim Difuse Textures|105,000|?|128|?|?|Skyrim Diffuse Textures|?|

**Description:** To be used with Skyrim's diffuse textures. Bit too sharp so I recommed to interpolating with the RDDB_ESRGAN_x4 model or mangaAttempt109 model See below for a link to Deorder's Google Drive for an already version.

## Normal Map Upscaling

|Name|Author|Scale|Purpose|Iterations|Batch Size|HR Size|Epoch|Dataset Size|Dataset|Pretrained Model|
|----|------|-----|-------|----------|----------|-------|-----|------------|-------|----------------|
|[Normal Maps](https://mega.nz/#!Sq52DIQD!v01R93hb8Je0_8aaXLiZwKzOslDv7-FEri5_FW7H-Pw)|alsa64|4|Normal Maps|36,000|27|128|?|?|Custom (Normal Maps)|[Normal Maps - Skyrim artifacted](https://drive.google.com/file/d/14eWzh-AG6BsXX3tSiPgfQKs_zPHDOwI7/view)|
|[Normal Maps - Skyrim artifacted](https://drive.google.com/file/d/14eWzh-AG6BsXX3tSiPgfQKs_zPHDOwI7/view)|Deorder|4|Skyrim Normal Maps|145,000|?|128|?|?|Skyrim Normal Maps|?|

**Description:** The first one is based on the second one it was trained, with a higher learning rate and insane n_workers and batch_size values. It is meant to replace the old Normal Map model from Deorder, but without adding BC1 compression to your normalmaps.

The second one was trained on Skyrim's Normal Maps, including compression artifacts, so it will have to be redone.

## Grayscale Upscaling

|Name|Author|Scale|Purpose|Iterations|Batch Size|HR Size|Epoch|Dataset Size|Dataset|Pretrained Model|
|----|------|-----|-------|----------|----------|-------|-----|------------|-------|----------------|
|[Skyrim Alpha](https://drive.google.com/file/d/1trYs4AuC9s2JWAbryHdNyy5cgYV-V8cH/view)|Deorder|4|Alpha Channel|105,000|?|128|?|?|Alpha Channels from Skyrim|?|

**Description:** Trained to upscale grayscale images, like specular or alpha etc.

## Artifact Removal

|Name|Author|Scale|Purpose|Iterations|Batch Size|HR Size|Epoch|Dataset Size|Dataset|Pretrained Model|
|----|------|-----|-------|----------|----------|-------|-----|------------|-------|----------------|
|[BC1 take 1](https://mega.nz/#!emAAQa6B!xItl6e7WIyq1ZbXXWtLaKn7M2it7j8Rx_-wvxDjWdQQ)|alsa64|1|BC1 Compression|100,000|2|128|111|1,800|Custom (Photos)|Failed Attempts|
|[BC1 take 2](https://mega.nz/#!r2hEAAAb!zdk-Ka6VCqVnKThtfJVYM0NnVBSUyeqsjYs-NgKjLkc)|alsa64|1|BC1 Compression|260,850|2|128|106|4,700|Custom (Photos / Manga)|[JPG (0-20%)](https://mega.nz/#!7io2gSQR!UB9u2k51daixTgC2H0LdOWzNlkDyIDHwxBX4BVY2J3k)|
|[JPG (0-20%)](https://mega.nz/#!7io2gSQR!UB9u2k51daixTgC2H0LdOWzNlkDyIDHwxBX4BVY2J3k)|alsa64|1|JPG compressed Images|178,178|2|128|52|6230|Custom (Photos / Manga)|[JPG (20-40%)](https://mega.nz/#!OzpFHYAD!0swA_J18bSygyVgMHac3P4kkBx6ZYUHNnL9qXhiu-9I)|
|[JPG (20-40%)](https://mega.nz/#!OzpFHYAD!0swA_J18bSygyVgMHac3P4kkBx6ZYUHNnL9qXhiu-9I)|alsa64|1|JPG compressed Images|140,798|2|128|42|6230|Custom (Photos / Manga)|[JPG (40-60%)](https://mega.nz/#!Kr5Q1C7C!yq4910SjvAyMS_40IhrOsShA21OXdP8rxfiMsEuYbW8)|
|[JPG (40-60%)](https://mega.nz/#!Kr5Q1C7C!yq4910SjvAyMS_40IhrOsShA21OXdP8rxfiMsEuYbW8)|alsa64|1|JPG compressed Images|100,000|2|128|31|~6.5K|Custom (Photos / Manga)|[JPG (60-80%)](https://mega.nz/#!6j4RRQBD!3CX7XN9ZEAeWR3aXBAsDRpxSfKbM8zR1N9GXgbP38Ig)|
|[JPG (60-80%)](https://mega.nz/#!6j4RRQBD!3CX7XN9ZEAeWR3aXBAsDRpxSfKbM8zR1N9GXgbP38Ig)|alsa64|1|JPG compressed Images|91,000|2|128|27|~6.5K|Custom (Photos / Manga)|[JPG (80-100%)](https://mega.nz/#!2uxwRYYT!2KgAsRac70jqYYXyOvQ5HSd4ipoqC0WGB4Md2Su_OM8)|
|[JPG (80-100%)](https://mega.nz/#!2uxwRYYT!2KgAsRac70jqYYXyOvQ5HSd4ipoqC0WGB4Md2Su_OM8)|alsa64|1|JPG compressed Images|162,000|2|128|51|~6.5K|Custom (Photos / Manga)|[BC1 take 1](https://mega.nz/#!emAAQa6B!xItl6e7WIyq1ZbXXWtLaKn7M2it7j8Rx_-wvxDjWdQQ)|
|[JPG PlusULTRA](https://de-next.owncube.com/index.php/s/jetoMQkKNLfRkYY)|twittman|1|JPG compressed Images|130,000|1|?|150|937|Custom (Manga)|Failed Attempts|
|[Dedither](https://mega.nz/#!2jA1lY4D!HIrqgTbJt2AyQ12vKXLaNqZXIPnQrG4TfCJ7wesiEz0)|alsa64|1|Dithered Images|126,900|2|128|53|4,700|Custom (Photos / Manga)|[JPG (0-20%)](https://mega.nz/#!7io2gSQR!UB9u2k51daixTgC2H0LdOWzNlkDyIDHwxBX4BVY2J3k)|

**Description:**  Models to remove compression aritfacts. The BC1 take 2 model is better than my first BC1 model attempt for 1x, It also might improve the color difference somewhat. The Dataset is based on the JPG dataset, slightly balanced to contain less manga styled images. Note that BC1 compression is also used for the RGB channel in BC3. BC1=DXT1, BC3=DXT5. Do not use any of them for uncompressed textures.

## Dual Purpose

|Name|Author|Scale|Purpose|Iterations|Batch Size|HR Size|Epoch|Dataset Size|Dataset|Pretrained Model|
|----|------|-----|-------|----------|----------|-------|-----|------------|-------|----------------|
|[dither_4x_flickr2k_sr](https://drive.google.com/file/d/1CRauqU0NDM40c1mafvoJnj6IV30YhAou/view)|Jacob_|4|Ordered Dithering|280,000|20|128|?|2650|Flickr2K|?|
|[dither_4x_flickr2k_esrgan](https://drive.google.com/file/d/1CRauqU0NDM40c1mafvoJnj6IV30YhAou/view)|Jacob_|4|Ordered Dithering|280,000|16|128|?|2650|OST|[dither_4x_flickr2k_sr](https://drive.google.com/file/d/1CRauqU0NDM40c1mafvoJnj6IV30YhAou/view)|

**Description:** SR model trained on photos downscaled with ordered dithering (256 colors). Should be interpolated with the ESRGAN model below, sample is with alpha 0.7. For the ESRGAN model I started with the SR model and continued training using the OST dataset ([sample](https://imgsli.com/MzU0OQ)).

## Others

|Name|Author|Scale|Purpose|Iterations|Batch Size|HR Size|Epoch|Dataset Size|Dataset|Pretrained Model|
|----|------|-----|-------|----------|----------|-------|-----|------------|-------|----------------|
|[normals generator](https://drive.google.com/file/d/1uksv1uyyZjQcU4567OrfU0w2NECcG8dY/view)|LyonHrt|1|Difuse to Normal|215,000|1|128|45|4,536|Custom (?)|none|

**Description:**  The model was trained on dithered tiles using either Riemersma or FloydSteinberg with 32 to 512 colors randomly.

## Other Sources:

[Deorder's Skyrim Model Google Drive](https://drive.google.com/drive/folders/1m1sgHiSZkmI4NbiXeBEZasf94WPqEsNF)

**Description:** Contains interpolated models in addition to models that are on this wiki.

[Cartoon Painted Models](https://esrgan.blogspot.com/2019/01)

**Description:** I won't add direct links for now.