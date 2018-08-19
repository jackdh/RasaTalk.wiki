For a more detailed view on best type of training data to supply your best bet is to head straight to [Rasa NLU](https://rasa.com/docs/nlu/) and check out the official documentation. RT plans to make it all super easier however.

## Creating an agent.

All training data starts with an `Agent`. You can think of agents as individual chatbots. So head over to the agents tab

![An arrow pointing to the agents tab](https://user-images.githubusercontent.com/1907451/44312279-90664c00-a3ed-11e8-8545-daeec163081c.png)

Once you are there you can create a new agent on the right hand side. The only required field is the agent name.

![The minimum values required for making a new agent.](https://user-images.githubusercontent.com/1907451/44312296-c4da0800-a3ed-11e8-8ff5-f6b0f4b657b8.png)

## Add some intents

Every time a user asks the chatbot a question the intent behind the question is attempted to be found. This is where we train our chatbot to guess the correct intent.

Firsly add some intents below like so

![The intents page](https://user-images.githubusercontent.com/1907451/44312343-78db9300-a3ee-11e8-98d7-9e0faef1b558.png)

You can add as many intents as you like. Currently they can be any name / prefixes. However we suggest using characters which do not need to be URL encoded such as `#`'s.

## Add some expressions

Expressions should be examples of how the user would trigger this intent. As stated above please refer to RASA NLU's official documentation on the best types of expressions to create.

You can add expressions in three ways.

1. One at a time pressing enter to add them.
2. Multiple at once by pasting them one line at a time.
3. Using a variation generator. This should be used with care however can be useful if you'd like to create alot of training data which switches out a couple of words.

https://user-images.githubusercontent.com/1907451/44312381-e687bf00-a3ee-11e8-9d72-3283898ff782.png

