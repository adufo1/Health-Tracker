# Android Project 5 - BitFit

Submitted by: **Adaeze Ufomadu**

**BitFit** is a health metrics app that allows users to track how many hours they sleep and how many cups of water they drink each day. Users tap a button to open a create entry screen, type in their numbers, and save. All past entries show in a scrollable list on the main screen, along with averages and a simple trend. The layout changes when the phone is turned sideways.

Time spent: **36** hours spent in total

## Required Features

The following **required** functionality is completed:

- [x] **At least one health metric is tracked (based on user input)**
  - Chosen metric(s): `Hours of sleep and cups of water per day`
- [x] **There is a "create entry" UI that prompts users to make their daily entry**
- [x] **New entries are saved in a database and then updated in the RecyclerView**
- [x] **On application restart, previously entered entries are preserved (i.e., are *persistent*)**

The following **optional** features are implemented:

- [x] **Create a UI for tracking averages and trends in metrics**
- [ ] **Improve and customize the user interface through styling and coloring**
- [x] **Implement orientation responsivity**
- [ ] **Add a daily photo feature**

The following **additional** features are implemented:

- [x] Input check that shows a message if a field is empty or not a number

## Video Walkthrough

Here's a walkthrough of implemented user stories:

<img src='walkthrough.gif' title='Video Walkthrough' width='' alt='Video Walkthrough' />

GIF created with ScreenToGif

## Notes

The hardest part was setting up Room, since the lab used an older setup than what current Android Studio expects. I also had to make sure the database calls ran off the main thread. The create entry screen saves to the database and then closes, and the main screen updates on its own because it reads the list from the database. For orientation, I made a separate landscape layout that puts the info on the left and the list on the right.

## License

    Copyright 2026 Adaeze Ufomadu

    Licensed under the Apache License, Version 2.0 (the "License");
    you may not use this file except in compliance with the License.
    You may obtain a copy of the License at

        http://www.apache.org/licenses/LICENSE-2.0

    Unless required by applicable law or agreed to in writing, software
    distributed under the License is distributed on an "AS IS" BASIS,
    WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
    See the License for the specific language governing permissions and
    limitations under the License.
