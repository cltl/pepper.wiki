# Structure

## 1. Apps & Events
This package revolves around _Apps_, which program some robot behaviour.
_Apps_ provide events for each sensory experience the robot 'perceives'. These events are (thus far):
- ``on_image`` for every frame captured by robot camera
- ``on_object`` for each object detected in a camera frame
- ``on_face`` for each face detected in a camera frame
- ``on_face_known`` when detected face is 'known' to the robot
- ``on_face_new`` when detected face is 'new' to the robot
- ``on_audio`` for every frame of audio captured by robot microphone
- ``on_utterance`` for every segmented piece of speech-audio
- ``on_transcript`` for every utterance that can be resolved into text

More events are sure to come in the future!

## 2. Platforms & Devices

In order to run _Apps_ made with this framework on multiple platforms, abstractions have been made for all host specific devices:
- ``AbstractCamera``
- ``AbstractMicrophone``
- ``AbstractTextToSpeech``

Implementations have been made for Naoqi Platforms, using the Camera / Microphone / AnimatedSpeech from Pepper / Nao,
and for Laptop / PC Platforms (tested on Windows and Mac), using the built in Webcam / Microphone / Google Text-to-Speech instead.
It should be possible to extend this to other devices later on, as well.
Being able to run applications on your host device gives the advantage that you can run and test the application without needing the robot.

In order to create an application, one needs to create a class that inherits from the Application of the target platform.
These can be easily switched around, as is demonstrated below:

```python
from pepper.framework.naoqi import NaoqiApp
from pepper.framework.system import SystemApp

APP = NaoqiApp or SystemApp

class MyApp(APP):
    def on_transcript(self, transcript, audio):
        self.text_to_speech.say("Right you are!")
        
if __name__ == '__main__':
    MyApp().start()
```

## 3: Intentions

When Applications get bigger, the need for more structure arises. That is where _Intentions_ come in.
Within each _App_, the user programs one or several _Intentions_ (The 'I' in [BDI](https://en.wikipedia.org/wiki/Belief–desire–intention_software_model)).
These intentions act as subgoals within each application. An example is demonstrated below.

```python
from pepper.framework.system import SystemApp
from pepper.framework import AbstractIntention

class IdleIntention(AbstractIntention):
    def on_face_new(self, bounds, face):
        self.app.intention = MeetNewPersonIntention()
        

class MeetNewPersonIntention(AbstractIntention):
    def __init__(self):
        super(MeetNewPersonIntention, self).__init__()
        self.text_to_speech.say("What is your name?")
        
    def on_transcript(self, transcript, audio):
        self.text_to_speech.say("Nice to meet you!")
        self.app.intention = IdleIntention(self.app)
        
if __name__ == '__main__':
    # Boot Application
    app = SystemApp()  # Run on PC

    # Boot Intention
    intention = IdleIntention(app)

    # Link (Default) Intention to App
    app.intention = intention

    # Start App (a.k.a. Start Microphone and Camera)
    app.start()
```

## 4: Structured data
In order to store knowledge in the brain, we need to parse unstructured natural language and transform it to triples.
For this purpose, and following [GRaSP](https://github.com/cltl/GRaSP), we have designed a _json_ template that allows us to transmit this information between modules. 


```json
{
  "subject": {
    "id": "str: URI for this instance",
    "label": "str: label to refer to this instance (lower case)",
    "type": "str: one of leolani's 35 classes, or similar", 
    "confidence": "float: value between 0-1",
    "position": "str: beginPosition-endPosition"
  },
  "predicate": {
    "type": "str: one of leolani's 21 predicates, or similar", 
    "confidence": "float: value between 0-1",
    "position": "str: beginPosition-endPosition"
  },
  "object": {
    "id": "str: URI for this instance",
    "label": "str: label to refer to this instance (lower case)",
    "type": "str: one of leolani's 35 classes, or similar", 
    "confidence": "float: value between 0-1",
    "position": "str: beginPosition-endPosition"
  },
  "output_meta": {
    "type": "categorical: [subject, predicate, object]",
    "format": "categorical: [list, bool]"
  },
  "input_meta": {
    "raw": "str: original input parsed/sensed (transcript or image)",
    "type": "categorical: [statement, question, experience]",
    "author": "str: label of person producing the input",
    "chat": "str: chat ID",
    "turn": "str: turn ID",
    "date": "datestamp: date when input was produced",
    "attributions": {
      "certainty": "categorical: [certain, possible, probable, underspecified]",
      "sentiment": "categorical: [negative, positive]",
      "emotion": "categorical: [anger, disgust, fear, happiness, sadness, surprise]"
    }
  }
}
```

## Considerations
* Entity/Predicate types (subject and objects): In general, recognized/parsed ``types`` are the ones present in the ontology. However, it is also possible to have unknown types, in which case these types will be created in the ontology.
* Case folding: All fields (type, label, author, and attribution) should be lowercase, except for ``raw``. [Snake case](https://en.wikipedia.org/wiki/Snake_case) (replacing spaces with underscores) should be also followed when needed.
* Positions: It is necessary to keep track of where in the raw input was the subject/predicate/object mentioned. As such, for an utterance as 'Piek likes pizza' should return ``positions`` like '0-3', '5-9' and '11-15' respectively.
* Entity URI: Use full valid URIs for IDs (i.e. http://cltl.nl/leolani/world/piek)
