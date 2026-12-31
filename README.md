# 3d-unity-service

Rules for a business that serves people: guests with patience, staff who take a pause, and reviews that name the person they are about. Plain C#, deterministic: the same numbers give the same day, so time away can be calculated.

### Install

In Unity open Window > Package Manager > + > Add package from git URL and enter the URL with the version tag:

```text
https://github.com/IT-Kamianets/3d-unity-service.git#v<version>
```

or add it to `Packages/manifest.json` of the game (pin a tag, never a branch):

```json
{
  "dependencies": {
    "com.itkamianets.3d-unity-service": "https://github.com/IT-Kamianets/3d-unity-service.git#v0.2.0"
  }
}
```

The versions are listed on the [releases page](https://github.com/IT-Kamianets/3d-unity-service/releases) with their changelog. Unity needs 6000.7 or newer.

### Logic

- `WaitingLine` and `Waiter`: every guest has their own patience; `WhoLeaves` finds who gives up.
- `Attention`: counts how long somebody does nothing. `Pauses.In` says if and when a person takes a pause in an hour.
- `Opinion`: turns what a guest noticed (`Impression`: score and weight) into stars and into the one thing they write about.
- `ReviewBook`: the latest reviews, the score of each person, unseen ones.
- `Chance`: repeatable random numbers from an id.

### Status

Used by Coffee Shop Business Simulator.
