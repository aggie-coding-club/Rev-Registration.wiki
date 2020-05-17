## Session format
```text
{
    "user_id": "email@google.com", // Used so we can access their name
    "last_term": "201931",  // Used so we can get the last term in case it's wiped (i.e. refreshing on /schedule)
    "terms_data": {
        "201931": {
            "coursecards": [
                {
                    "honors": "no_preference",
                    "web": "no_preference",
                    "course": "CSCE 121",
                    "sections": [
                        "sectionid0", "sectionid1"
                    ]
                }
            ],
            "availabilites": [
                {
                    "startTime": 1000,
                    "endTime": 1100,
                    "day": 0
                }
            ],
            "savedschedules": [
                [
                    "sectionid0", "sectionid1"
                ],
                [
                    "sectionid0", "sectionid2"
                ]
            ]
        }
    }
}
```