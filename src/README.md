# Mergington High School Activities

A super simple website application that allows students to view and sign up for extracurricular activities.

## Features

- View all available extracurricular activities
- Sign up for activities

## Difficulty tracks

Activities may include an optional `difficulty` field set to `Beginner`,
`Intermediate`, or `Advanced` (for example, `"difficulty": "Intermediate"` in
an activity's details). Omit the field for activities open to all levels;
these cards do not display a difficulty label. Existing activities remain
open to all levels unless a difficulty is assigned.

The sidebar difficulty filter selects one level at a time. Its **All** option
shows only activities with no specified difficulty, not every difficulty.
It works together with search, category, day, and time filters.

The activities API accepts `?difficulty=Beginner`, `?difficulty=Intermediate`,
`?difficulty=Advanced`, or `?difficulty=all` (missing or null difficulty).
Omitting the query parameter returns activities of every difficulty.

## Manga Maniacs

Find Manga Maniacs in the activity list or use the Tuesday filter. The club explores
Japanese Manga (graphic novels), meets Tuesdays at 7pm, and has room for 15 people.
It is included in the starter activities loaded when the activities database is empty.

## Development Guide

For detailed setup and development instructions, please refer to our [Development Guide](../docs/how-to-develop.md).
