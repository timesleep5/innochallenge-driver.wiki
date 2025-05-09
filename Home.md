Our input pipeline consists of the following steps:
- [SoundFileProvider](https://github.com/timesleep5/innochallenge-driver/wiki/SoundFileProvider): stores the sound file and returns the file path
- Transcriptor: transcribes the sound file and returns it as text
- DataExtractor: extracts the relevant information from the text into a structured format (json)
- [DataValidator](https://github.com/timesleep5/innochallenge-driver/wiki/DataValidator): validates the created schema for correct datatypes and existing values
- [DataSender](https://github.com/timesleep5/innochallenge-driver/wiki/DataSender): sends the data of the json to the Optimizer
