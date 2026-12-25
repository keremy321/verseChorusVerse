# VerseChorusVerse

A music browser interface in Java Swing, built to show selection sort at work. It has pages for artists, albums, songs and lyrics, with a custom design.

This is a small course project from 2024. It runs on placeholder data such as "ARTIST 1", not a real music library.

## What works

- Browsing between the artist, album, song and lyrics pages
- Sorting artists by popularity or number of songs, in either direction, with a hand-written selection sort

`SelectionSort.java` also has sorts for albums and songs, but those pages don't use them yet. Sorting artists by year isn't implemented.

## Run it

You need Java 21 or newer. Open the folder in IntelliJ IDEA as a Maven project and run `org.versechorusverse.Main`. The app has no external dependencies.

## Built with

Java 21, Swing, Maven
