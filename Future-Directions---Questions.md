# Future Directions + Questions

- What data needs to be exchanged between the remote receiver and the beacon? Is it RTCM? If so, what version, how do we understand what exactly we're sending?
- On the local device (iOS/Android), can we passively (without pairing with every single beacon) get this information (suspect yes because of NTRIP server + there's an RTK GraphQL api as well)
- Does something like iOS and Android allow you to interact with localization services (what is the depth of this? We might need more than just lat/longitude from the API)
- Can you gather the remote and local information necessary to fully complete the correction?
- Can we run the computation on the OS often enough for it to be useful?
- How do we isolate the components of RTK-LIB that we need for this?