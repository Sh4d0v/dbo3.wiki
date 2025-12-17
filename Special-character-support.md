# Prepare
> Original tutorial: https://www.ascensiongamedev.com/topic/771-replacing-fonts-and-adding-font-characters/
---

📦 **MonoGameSetup 3.7.1 Windows Installer:** 
* 💾[Download `MonoGameSetup.exe`](https://github.com/MonoGame/MonoGame/releases/download/v3.7.1/MonoGameSetup.exe)
* 💾[Download `MonoGameSetup.exe` from Mirror](https://www.ascensiongamedev.com/resources/filehost/240d078be62334f52f118b206d11d41e.zip)

📂 **fonts and shaders** 
* 💾[Intersect-Assets/fonts and shaders/](https://github.com/AscensionGameDev/Intersect-Assets/tree/main/fonts%20and%20shaders)
* 💾[`ZIP`](https://github.com/AscensionGameDev/Intersect-Assets/archive/refs/heads/main.zip)

![](https://www.ascensiongamedev.com/resources/filehost/80ca9bb069fdc2e360a3218dd5abe59e.png)

# Ready-to-paste code for files .spritefont:
> You must add your code with symbols to each .spritefont file before compiling it.

![](http://www.ascensiongamedev.com/resources/filehost/b927c317f79d624206d69df2a59a0f77.png)

## Polish 🇵🇱
```xml
<!-- Latin Extended-A (Polish characters) -->
<CharacterRegion>
    <Start>&#x0100;</Start>
    <End>&#x017F;</End>
</CharacterRegion>
```

## Russian 🇷🇺
```xml
<!-- Cyrillic (Russian) -->
<CharacterRegion>
    <Start>&#x0400;</Start>
    <End>&#x04FF;</End>
</CharacterRegion>

<!-- Cyrillic Supplement -->
<CharacterRegion>
    <Start>&#x0500;</Start>
    <End>&#x052F;</End>
</CharacterRegion>
```
## Arabic 🇸🇦
```xml
<!-- Arabic -->
<CharacterRegion>
    <Start>&#x0600;</Start>
    <End>&#x06FF;</End>
</CharacterRegion>

<!-- Arabic Supplement -->
<CharacterRegion>
    <Start>&#x0750;</Start>
    <End>&#x077F;</End>
</CharacterRegion>

<!-- Arabic Extended-A -->
<CharacterRegion>
    <Start>&#x08A0;</Start>
    <End>&#x08FF;</End>
</CharacterRegion>
```
## Vietnamese 🇻🇳
```xml
<!-- Vietnamese -->
<CharacterRegion>
    <Start>&#x0100;</Start>
    <End>&#x017F;</End>
</CharacterRegion>

<CharacterRegion>
    <Start>&#x0180;</Start>
    <End>&#x024F;</End>
</CharacterRegion>

<CharacterRegion>
    <Start>&#x0300;</Start>
    <End>&#x036F;</End>
</CharacterRegion>
```
## Chinese 🇨🇳
```xml
<!-- Chinese (CJK Unified Ideographs) -->
<CharacterRegion>
    <Start>&#x4E00;</Start>
    <End>&#x9FFF;</End>
</CharacterRegion>

<!-- CJK Extension A -->
<CharacterRegion>
    <Start>&#x3400;</Start>
    <End>&#x4DBF;</End>
</CharacterRegion>

<!-- CJK Compatibility -->
<CharacterRegion>
    <Start>&#xF900;</Start>
    <End>&#xFAFF;</End>
</CharacterRegion>
```
## Japanese 🇯🇵
```xml
<!-- Hiragana -->
<CharacterRegion>
    <Start>&#x3040;</Start>
    <End>&#x309F;</End>
</CharacterRegion>

<!-- Katakana -->
<CharacterRegion>
    <Start>&#x30A0;</Start>
    <End>&#x30FF;</End>
</CharacterRegion>

<!-- Katakana Extensions -->
<CharacterRegion>
    <Start>&#x31F0;</Start>
    <End>&#x31FF;</End>
</CharacterRegion>

<!-- Fullwidth forms -->
<CharacterRegion>
    <Start>&#xFF00;</Start>
    <End>&#xFFEF;</End>
</CharacterRegion>

<!-- Kanji -->
<CharacterRegion>
    <Start>&#x4E00;</Start>
    <End>&#x9FFF;</End>
</CharacterRegion>
```

# Compiling
> After making all changes, compile everything in the MonoGame Pipeline.
> [!WARNING]
> For the compilation to be successful, the fonts used must be installed on the system.

![](http://www.ascensiongamedev.com/resources/filehost/4a01148962f309158819fe87ceb163ce.png)

The pipeline will tell you how compiling goes and if there are problems the status window will tell you more.
![](http://www.ascensiongamedev.com/resources/filehost/a566536790cd856e310fe9a65f5c4a63.png)

# Installing new fonts
> After compiling all the elements, you need to copy the new fonts to the existing files in the Client/Resources/Fonts directory. Simply overwrite these files and restart the client.

> [!WARNING]
> In my case, I also had to convert the string file (strings.json) to UTF-8. Remember to check the encoding of your files.