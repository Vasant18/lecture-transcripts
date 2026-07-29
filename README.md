# Lecture Transcripts → Knowledge Base

Raw lecture transcripts (Blockchain, Web Dev, AI/ML, Java DSA, C++ DSA) converted into detailed, self-contained HTML knowledge bases — full teaching resources, not summaries.

Each knowledge base includes an executive summary, learning objectives, concept dependency graphs, worked problems with brute-force + optimized solutions, dry runs, complexity analysis, line-by-line walkthroughs, runnable code, common mistakes, interview questions, and a cheat sheet.

## Layout

```
<Track>/
  transcripts/<lecture-dir>/
    transcript.txt   # raw transcript
    transcript.srt    # subtitle-timed transcript
    notes.md          # working notes
  notes/<Topic>-Knowledge-Base.html
```

Tracks: `Blockchain/`, `Web-Dev/`, `AI-ML/`, `Java-DSA/`, `Cpp-DSA/`.

`prompts/transcript-to-knowledge-base.md` is the format spec each knowledge base follows. See `HANDOFF-notes-builder.md` for the full build process, house style, and lessons learned.

## Note

Lecture audio/video recordings (`.wav`, `.webm`) are excluded from this repo (exceed GitHub's file size limits) — only transcripts, notes, and generated knowledge bases are tracked.
