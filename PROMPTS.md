# Copy-paste media prompts

These are starting points for the linked tools. Replace bracketed fields. Model support differs: a prompt cannot add a feature a model does not have.

## Product photo

```text
Studio photograph of [PRODUCT] on a matte warm-white background. Soft key light from the upper left, subtle contact shadow, realistic surface texture. Product fully visible, centered, with generous clean space around it. No extra objects, no invented text or logos. Square composition.
```

## Editorial cover

```text
Editorial illustration about [TOPIC]. One clear focal subject, bold silhouette, limited palette of [COLORS], strong light-and-dark separation. Keep the upper third visually quiet for a headline that I will add later. Wide landscape composition. No rendered lettering.
```

## Consistent visual series

```text
Create an image of [SUBJECT] in this art direction: [MATERIAL], [PALETTE], [LIGHTING], [CAMERA ANGLE], [BACKGROUND]. Keep the framing and lighting consistent with the supplied reference, if this model supports reference images. Change only [VARIABLE].
```

## Short product video

```text
A single continuous shot of [PRODUCT] on a clean studio surface. The camera makes a slow, small arc from left to right. Soft side lighting. The product retains its shape and markings. No scene cuts, no new objects, no added text. [DURATION] seconds, [ASPECT RATIO].
```

## Image-to-video

```text
Animate the supplied image with a gentle camera push-in and subtle movement in [BACKGROUND ELEMENT]. Preserve the subject's appearance and the original composition. One continuous shot with restrained motion. No cuts or scene changes.
```

## Music direction

```text
Instrumental [GENRE] for a [USE CASE]. Mood: [MOOD]. Tempo around [BPM] BPM. Instruments: [INSTRUMENTS]. Start with a simple motif, add a restrained middle layer, and finish with a clean ending. No vocals.
```

## Sound effect

```text
[SOUND SOURCE] in a [SPACE OR ENVIRONMENT]. [DURATION] seconds. [DISTANCE AND PERSPECTIVE]. Isolated sound with no music or speech. Include a brief clean tail.
```

## Voiceover test script

For text-to-speech tools, paste the words you want spoken. Keep style instructions in a separate control if the tool provides one.

```text
I used to open five different apps to finish one small project. Now I start with the result I need, choose the right tool, and get back to making things.
```

## Batch voiceover preparation

Split a script into numbered paragraphs before sending it to a TTS tool. Use filenames such as `01-intro.wav`, `02-problem.wav`, and `03-result.wav` if the tool supports separate exports. Start with a short sample to check names, numbers and pronunciation.

## Transcription setup

For Whisper-based tools, select the correct source language when known. Choose a transcription task to retain the original language; translation mode in standard Whisper translates into English. Use SRT or VTT if you need timestamps, and review names and numbers before publishing.
