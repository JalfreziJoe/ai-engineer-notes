# Introduction to AI Engineering

## Message roles

Use the system role to define the structure and rules for a chat. Include relevant context and constraints, such as location or time requirements.

Other message roles include:

- **Developer:** Add application-level instructions. These take precedence over user instructions.
- **User:** Provide the user's request, question, or other input.
- **Assistant:** Include the assistant's replies or tool-call requests in the conversation.
- **Tool:** Return a tool's result to the conversation, typically with a `tool_call_id` linking it to the assistant's tool call.

## Prompting styles

Prompting style describes how much guidance or how many examples you include in a prompt.

- **Zero-shot prompting:** Give the model an instruction without examples. This works well for familiar, straightforward tasks.

  ```text
  Classify the sentiment of this review as positive, neutral, or negative:
  "The food was delicious, but service was slow."
  ```

- **Few-shot prompting:** Include examples of the task and the expected answers. This helps the model follow a particular pattern, label set, or output format.

  ```text
  Review: "Loved the friendly staff."
  Sentiment: positive

  Review: "The room was small, but acceptable."
  Sentiment: neutral

  Review: "The food arrived cold."
  Sentiment:
  ```

## Sampling parameters

### Temperature

Temperature controls how much risk or creativity the model uses in its response:

- **Higher temperature:** The model takes more creative risks. Some models have a maximum value.
- **Lower temperature:** The model is more conservative and predictable.

### Top-p

The model has many possible next words. Some are more likely than others. `top_p` limits how much of that probability distribution the model considers:

- `1.0`: Default; consider the full distribution.
- `0.9`: Ignore the least likely options.
- `0.5`: Be more conservative.

`top_p` and temperature are usually fine at their defaults. If adjustment is needed, change temperature only.

## Chat Completions API

Use `response_format` with a JSON schema to request structured output.

```js
await openai.chat.completions.create({
  model: MODEL,
  messages: [
    {
      role: "user",
      content: "Suggest 3 Star Trek characters who were badass",
    },
  ],
  response_format: sampleSchema,
});
```

The schema is a JavaScript object:

```js
export const giftSchema = {
  type: "json_schema",
  json_schema: {
    name: "star_trek_characters",
    schema: {
      type: "object",
      properties: {
        character: {
          type: "array",
          items: {
            type: "object",
            properties: {
              name: { type: "string" },
              rank: { type: "string" },
              why_are_they_a_badass: { type: "string" },
            },
            required: ["name", "rank", "why_are_they_a_badass"],
          },
        },
      },
      required: ["character"],
    },
  },
};
```

## Responses API

The Responses API is a newer approach than the Chat Completions API:

```js
await openai.responses.create({
  model: "a model",
  input: "What is the best way to cook an egg?",
});
```

The output is a response object with an `output_text` string. The `input` can also be an array of messages:

```js
input: [
  {
    role: "user",
    content: "A user message",
  },
  {
    role: "system",
    content: "Context and rules to follow",
  },
];
```

```js
await openai.responses.create({
  model: process.env.AI_MODEL,
  input: "Suggest 3 Star Trek characters who were badass",
  text: {
    format: sampleResSchema,
  },
});
```

```js
export const giftSchemaResponses = {
  type: "json_schema",
  name: "star_trek_characters",
  schema: {
    type: "object",
    additionalProperties: false, // Important: disallow undeclared properties
    properties: {
      character: {
        type: "array",
        items: {
          type: "object",
          additionalProperties: false,
          properties: {
            name: { type: "string" },
            rank: { type: "string" },
            why_are_they_a_badass: { type: "string" },
          },
          required: ["name", "rank", "why_are_they_a_badass"],
        },
      },
    },
    required: ["character"],
  },
};
```

## Major difference in responses api
