ESBMC-AI is composed of multiple parts, ESBMC-AI is composed of __User Chat Mode__ and __Solution Generation Mode__ (activated by the `fix-code` command. Each component of ESBMC-AI interacts with ESBMC and the LLM separately.

The following figure showcases the design of ESBMC-AI, each system interacts separately with the AI model and contains its own message history, system message, and initial message to accomplish its requirements. While some details are omitted, the
diagram shows the essential interactions between each system.

![ESBMC-AI Overview](https://github.com/Yiannis128/esbmc-ai/assets/9535618/fe7a71ab-3165-4048-b402-c0b1edc925e4)

**TODO: Once the technical paper is published, cite it.**