> Source: https://www.odoo.com/documentation/19.0/applications/productivity/ai/voice.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/productivity/ai/voice.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/productivity/ai/voice.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/productivity/ai/voice.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/productivity/ai/voice.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/productivity/ai/voice.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/productivity/ai/voice.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/productivity/ai/voice.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/productivity/ai/voice.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/productivity/ai/voice.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/productivity/ai/voice.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/productivity/ai/voice.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/productivity/ai/voice.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/productivity/ai/voice.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/productivity/ai/voice.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/productivity/ai/voice.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/productivity/ai/voice.html)

- [Master](https://www.odoo.com/documentation/master/applications/productivity/ai/voice.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/productivity/ai/voice.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/productivity/ai/voice.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/productivity/ai/voice.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](improve_text.html)|
- [previous](email-templates.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Productivity](../../productivity.html)»
- [AI](../ai.html)»
- [AI voice transcription]()

# AI voice transcription[](#ai-voice-transcription)

Odoo AI can transcribe spoken audio into text and generate summaries from that transcript. This feature supports both meeting recordings and real-time dictation, making it easier to capture notes, decisions, and action items without manual typing.

Voice transcription converts spoken audio into a written transcript. Once a transcript is available, Odoo AI can generate a summary that highlights key information, such as:

- 

key discussion points

- 

 decisions

- 

 action items

- 

 next steps

 Transcription and summarization can be used for meetings, calls, quick dictations, and internal notes.

Note

 Voice transcripts can be created in the* Description* and* Notes* fields of most records, as well as in** Knowledge** articles.

Voice transcription works by temporarily recording audio during the session, replaying it for transcription, and generating a written transcript and summary. Once the transcription process is complete, the audio recording is automatically discarded. The recorded audio is not stored, replayable, or accessible from the database.

## Transcribe a meeting[](#transcribe-a-meeting)

To create a voice transcript, type`/`to open the[ powerbox](../../essentials/html_editor.html#essentials-html-editor-commands). Select Voice Transcript from the drop-down list. This creates a new text block. Click** Notes to add notes and details regarding the meeting. This is where information, such as a meeting agenda and attendees, can be added. Click** Transcript to switch to a live view of the transcript being created in real-time.

When the meeting is ready to begin, click** Start Recording.

Important

 Clicking** Start Recording may cause a pop-up in the browser, requesting access to a microphone. If permission is not given, the recording stops, and an error message appears. To combat this error, refresh the page and allow Odoo access to the microphone.

When the meeting has ended, click** Stop Recording. The recorded audio is then processed to generate a transcript and an AI summary. Once processing is complete, the audio recording is automatically discarded, leaving only the transcript and summary available.

The AI summary can be manually edited to provide additional insight, such as identifying meeting attendees by name, or specifying key points. The meeting notes can then be converted into an email recap, or shared directly via email by clicking the Share by email button.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/productivity/ai/voice.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](improve_text.html)|
- [previous](email-templates.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Productivity](../../productivity.html)»
- [AI](../ai.html)»
- [AI voice transcription]()