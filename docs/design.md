# Design

Pango is made of a pool of routines which carry out their job independently and in parallel.
Each single one of these routines, will possibly receive a work mandate from a fellow routine, process that work unit and pass the ball.

It's an assembly line, where every single step has a very constrained work to do and a dedicated queue for items to accomplish that work for.
Such queues usually carry a specific track (be it part of synchronization of user's library, of an album, a playlist, or a single track), but sometimes they only represent a semaphore or other types such as playlists.

The assembly line is made of the following routines:

```mermaid
flowchart TB
    classDef stage fill:#0b5394,stroke:#073763,color:#fff,stroke-width:2px
    classDef queue fill:#cfe2f3,stroke:#0b5394,color:#073763,stroke-width:2px
    classDef fanout fill:#e2efda,stroke:#38761d,color:#274e13,stroke-width:2px
    classDef gate fill:#fff2cc,stroke:#bf9000,color:#7f6000,stroke-width:2px

    CLI["pango sync<br/>library · playlist · album · track · fix"]

    subgraph GATE["start gate — Fetch starts only if both succeed"]
        direction LR
        IDX["Indexer<br/>scans ~/Music · index by Spotify ID (ID3)"]
        AUTH["Authenticator<br/>Spotify OAuth · session.json"]
    end

    IDX -- "semaphore<br/>chan bool · cap 1" --> FETCH
    AUTH -- "semaphore<br/>chan bool · cap 1" --> FETCH
    CLI --> FETCH

    FETCH["Fetcher<br/>Spotify API, serial per collection<br/>library → album → track → playlist"]
    FETCH --> QD["decide queue<br/>chan interface{} · *Track · buf 4096"]
    FETCH --> QM["mix queue<br/>chan interface{} · *Playlist · buf 4096"]

    QD --> DEC["Decider · ×4 workers<br/>index check-and-claim (mutex)<br/>skip if Installed / Online · collision = fatal<br/>YouTube search · max 2 concurrent searches<br/>circuit breaker: 3 consecutive failures"]
    DEC --> QC["collect queue<br/>chan interface{} · *Track · buf 4096"]

    QC --> COL["Collector · ×4 workers<br/>per track: 3 sub-tasks in parallel"]
    COL --> DL["Downloader<br/>YouTube audio → .download file"]
    COL --> LY["Composer<br/>Genius + LRCLIB · synced LRC preferred"]
    COL --> PA["Painter<br/>Spotify artwork → []byte · chan cap 1"]
    DL --> JOIN["join: waits for all 3<br/>failure = track dropped, sync continues"]
    LY --> JOIN
    PA --> JOIN

    JOIN --> QP["process queue<br/>chan interface{} · *Track · buf 4096"]
    QP --> PROC["Processor · ×4 workers<br/>loudnorm -14 LUFS · ID3 tags<br/>failure = sync abort"]
    PROC --> QI["install queue<br/>chan interface{} · *Track · buf 4096"]
    QI --> INST["Installer · ×1, serial<br/>moves to final path · index = Installed"]
    INST -- "semaphore<br/>chan bool · cap 1" --> MIX

    QM --> MIX["Mixer<br/>waits for Install to finish<br/>M3U / PLS · skips non-installed tracks"]
    MIX --> OUT["~/Music<br/>tracks + playlist files"]

    NOTE["queue lifecycle: Fetch closes decide + mix · Decider closes collect<br/>Collector closes process · Processor closes install"]
    NOTE -.-> QD
    NOTE -.-> QM

    class CLI,FETCH,DEC,COL,PROC,INST,MIX stage
    class QD,QM,QC,QP,QI queue
    class DL,LY,PA,JOIN fanout
    class IDX,AUTH,NOTE gate
```

## Indexer

Scans the music folder in order to parse all the assets that have been synchronized using Pango.
It is achieved by reading a specific custom ID3 metadata field corresponding to the Spotify track ID (which, in turn, is stuck into the MP3 file at processing time).

This is done to ensure that tracks collisions are properly handled and that already downloaded songs are skipped.

## Authenticator

Self-explainatory: handles Spotify authentication.

## Fetcher

Once Indexer and Authenticator succeed, they signal their status to the Fetcher, using a semaphor-like queue (of length of one and of boolean type).

The fetcher, then, goes through any given arg (be it the library, a playlist, an album, or a single track) and handles the fetching of data for each track composing the given collection, all from Spotify APIs.

That data is then parsed into a custom Track object which is passed to the Decider queue.

## Decider

For each Track passed over by the Fetcher, it queries every provider defined (currently YouTube), looking for a result that best matches the given track data.

## Collector

This component is split in three parts:

1. Downloader: downloads the result which the Decider picked for the given track.
2. Composer: queries every lyrics provider defined (currently Genius and LRCLIB) and — if found — downloads it, preferring synced LRC over plain text when available.
3. Painter: downloads the artwork from the URL which was given by Spotify APIs.

## Processor

The Processor applies further customization to the asset, such as normalizing the loudness of the track file to -14 LUFS (via `ffmpeg`'s `loudnorm`, Spotify reference) or encoding all the metadata collected as ID3 (MP3) metadata.

## Installer

Moves the file into its final location.

## Mixer

For each playlist passed for synchronization, bundles it into an M3U (default) or PLS file (selectable via `--playlist-encoding`) containing every track of the playlist that has been successfully installed.
