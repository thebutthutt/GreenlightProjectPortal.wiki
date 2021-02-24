# Project

```
{
    name: String,
    description: String,
    flags: {
        isNew: Boolean,
        isRecruiting: Boolean,
        isStarted: Boolean,
        isPaused: Boolean,
        isStopped: Boolean,
    },
    tags: [String],
    ownerEUID: String, //euid of owner
    ownerName: String, //pretty name of owner
    ownerEmail: String,
    contributors: [
        //list of extra contributers (can be empty)
        {
            contributorEUID: String, //euid
            contributorName: String, //pretty name
            contributorEmail: String,
        },
    ],
    sponsors: [
        //list of euids of sponsors, can be one or empty
        {
            sponsorEUID: String, //euid
            sponsorName: String, //pretty name
            sponsorEmail: String,
        },
    ],
    dateProposed: Date,
    datePromoted: Date,
    datePaused: Date,
    dateStopped: Date,
    image: String,
},
```