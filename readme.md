# Translator Demo

This project is a real-time multilingual voice bridge for phone calls, built as part of a startup initiative. It leverages Twilio, Deepgram, and OpenAI to enable seamless, live translation and voice synthesis between callers speaking different languages.

## Features
- Real-time speech-to-text transcription using Deepgram
- Live translation between languages using OpenAI
- Text-to-speech synthesis for translated audio
- Twilio integration for call handling and media streaming
- Demo UI for testing and showcasing the bridge

## Demo
The included `public/demo.html` provides a browser-based demonstration of the translation bridge. It allows users to simulate calls, select languages, and view live translation events.

## Example Code Snippet

Below is a simplified example of how real-time translation is handled in the backend:

```javascript
async function translateText(text, sourceLang, targetLang) {
	const response = await openai.chat.completions.create({
		model: 'gpt-4o-mini',
		messages: [
			{ role: 'system', content: `Translate from ${sourceLang} to ${targetLang}.` },
			{ role: 'user', content: text }
		]
	});
	return response.choices[0].message.content.trim();
}
```

---
### Speech-to-Text Integration (Deepgram)

```javascript
const { createClient } = require('@deepgram/sdk');
const deepgram = createClient(process.env.DEEPGRAM_API_KEY);

function startTranscription(audioStream, language) {
	const dg = deepgram.listen.live({ model: 'nova-2', language, encoding: 'mulaw', sample_rate: 8000 });
	dg.on('transcript', (data) => {
		const transcript = data.channel.alternatives[0].transcript;
		// Handle transcript
	});
	audioStream.pipe(dg);
}
```

---
### Text-to-Speech Synthesis (OpenAI)

```javascript
async function synthesizeSpeech(text, language) {
	const response = await openai.audio.speech.create({
		model: 'gpt-4o-mini-tts',
		voice: language === 'es' ? 'alloy' : 'alloy',
		input: text,
		response_format: 'wav',
		sample_rate: 16000
	});
	return Buffer.from(await response.arrayBuffer());
}
```

## Employee Credit
This project was developed collaboratively by the engineering team. Please contact the project owner for technical details or access to backend code.

## Note
The backend implementation (`server.cjs`) is excluded from public sharing to protect proprietary logic and intellectual property. Only the demo UI is available for review.

---
For more information or a private demo, please reach out to the project owner.
