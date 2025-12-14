Project Overview

This project is a mobile sleep tracking application built using Ionic (Angular). The app allows users to:

Log overnight sleep (bedtime and wake time)

Log daytime sleepiness using the Stanford Sleepiness Scale (1–7)

View both types of logged data in a clear, mobile-friendly interface

Enhance the experience via either persistent local storage OR a native device feature

The app is designed for college students who want a lightweight, low-friction way to reflect on sleep habits without the overhead of a fully automated sleep tracker.

Target User & Design Goals

Target user:
College students with irregular schedules who want quick, intentional sleep reflection rather than passive tracking.

Design goals:

Minimize friction when logging data (few taps, clear defaults)

Prioritize mobile-first UI patterns

Make logs easy to review without overwhelming the user

Follow Ionic and platform conventions (Android/iOS)

Features Implemented
1. Log Overnight Sleep

Users can log overnight sleep by entering:

Time they went to bed

Time they woke up

This data is represented using the OvernightSleepData class, which extends a shared SleepData base class.

Design rationale:

Logging is designed to be done after waking up, reducing cognitive load before sleep.

Time inputs are used instead of text to prevent formatting errors.

Only one overnight sleep entry is allowed per day to match real-world behavior.

2. Log Daytime Sleepiness (Stanford Sleepiness Scale)

Users can log sleepiness throughout the day using a 1–7 Stanford Sleepiness Scale, with:

Scale value (1 = very alert, 7 = very sleepy)

Timestamp of when the feeling occurred

This is implemented using the StanfordSleepinessData class.

Design rationale:

Supports multiple entries per day, reflecting experience sampling methodology.

Uses clear numeric scale with descriptive labels to reduce ambiguity.

Logging is quick and suitable for short check-ins (e.g., before/after caffeine).

3. View Logged Data

Users can view:

Overnight sleep logs

Daytime sleepiness logs

These may be displayed:

Together in a combined feed, or

Separately by category

Design rationale:

Chronological ordering helps users see patterns over time.

Distinct visual styles differentiate sleep vs. sleepiness entries.

No charts were required, but the structure supports future extensions

How to Run the Project
cd sleeptracker
npm install
ionic serve


The app runs at:
http://localhost:8200

Reflection

This assignment emphasized design decisions over raw functionality. Implementing sleep logging forced tradeoffs between simplicity and expressiveness, especially on mobile. Ionic’s component system made it easier to follow platform conventions, but thoughtful UI decisions were still required to reduce friction and prevent errors.

Given more time, future improvements could include:

Editing/deleting logs

Visual summaries or trends

Cross-device sync
