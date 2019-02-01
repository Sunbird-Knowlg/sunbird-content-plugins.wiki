# Overview

Introducing a MMCQ plugin to allow users more than one correct answers multi-choice question to the stage.

# Editor

The editor module will consist of a question editor form:
It allows user to add multiple answers by enabling toggle button. If true/ON user can able to select 2 options as answers for creating question

![](https://res.cloudinary.com/dyv5xp0ff/image/upload/v1549012357/MMCQ.png)

### Configurations

- Media types allowed for question (text, image, audio)
- Media types allowed for options (text, image, audio)
- Max allowed characters for text input.
- Can make options multiple answers correct

## Preview Section

Dynamic preview will be enabled for user to visualize the question as it will be rendered by Genie.
And now user can slect more than one answers

## Help Section

The help section will enable contextual help about the current field that the user is editing.

## Question Model Data

````
{
  "question": {
    "text": "Question Text Here",
    "image": null,
    "audio": null
  },
  "options": [
    {
      "text": "Option - 1",
      "image": null,
      "audio": null,
      "score": 1,
      "answer": true
    },
    {
      "text": "Option - 2",
      "image": null,
      "audio": null,
      "score": 1,
      "answer": true
    },
    {
      "text": "Option - 3",
      "image": null,
      "audio": null,
      "score": 1,
      "answer": false
    }
  ]
}
````

# Renderer

We will use HTML to render the question and the options. The option fields will be rendered dynamically in a grid based on the number.


## Evaluation

If partial score enabled: 
