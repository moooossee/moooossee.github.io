+++
title = "Files and documents"
description = "Read photos and scans, create images and documents, and find your files again in Moose."
weight = 3
+++
## Add an attachment

Use the attachment button in the composer, drag a file into the conversation, or paste a screenshot. Moose accepts images, PDFs, text files, Markdown, and code.

Attachments appear as compact previews above the message box. Choose one to preview it or use its remove button before sending. Attachments and drafts can remain available between sessions, so you can come back to a conversation without starting again.

## Images

Select a model with vision support before asking about an image. A text-only model does not gain vision capabilities from an attachment.

Images are also available with compatible OpenRouter, NVIDIA NIM and Cloudflare Workers AI models. For a manually added custom model, enable **Images** in the provider's model settings only if the service accepts image input. The model browser's **Image Input** filter can help you find Ollama models that understand pictures. See [Models and providers](@/docs/models-and-providers.md#find-a-model).

Open an image in a sent message to see a larger preview. Choose **Fit Image to Window** or **100%** to view it at its original size. When the message has several images, use the previous and next buttons or the **Left** and **Right** arrow keys to browse them. The save action follows the image you're viewing.

## Create and edit images

1. Choose **Create Image** beside the message box. Open **Image Models** to install the local image engine and download a model that can create images.
2. Write a prompt, choose a model and select a preset or adjust the size and settings in **Image Settings**. This page shows whether Moose detects a usable GPU. Choose **Use CPU** if the graphics card cannot load the model.
3. Choose **Generate**. The result stays in the chat, where you can preview it or save a copy.

To change an existing image, choose **Edit Image** from the image in a chat or from its menu in Files. Choose a model that supports editing, describe the change, and generate a new image. For a larger copy, choose **Increase Resolution…** from the chat's image actions. Moose offers to download the Real-ESRGAN upscaler the first time you use it.

Engine and model downloads need an internet connection and disk space. Image generation and editing run on your device.

## PDFs and text

Moose extracts selectable text from PDFs. With a recognition model installed and selected, it can also read scans during PDF import.

Text, Markdown, and code files can supply context for a conversation. Model context limits still apply, so the model may not receive an entire large document in one request.

With Ollama, Moose makes room for an answer by selecting relevant excerpts and fitting recent conversation history around them. Sources are selected passages, not a promise that the model has read the whole document. If the current question and attachments leave too little room, shorten the question or use fewer files. See [longer chats and incomplete answers](@/docs/models-and-providers.md#longer-chats-and-incomplete-answers).

Sent document attachments show their file type and size. PDFs also show their page count. Select a document to preview it.

## Recognize text in photos and scans

Open **Preferences → Text Recognition**, install the languages or writing systems you need, and select them. The downloaded models work offline.

For a photo, import it into Files and choose **Recognize Text…** from its menu. Use **Use Recognized Text** if you want to include the photo's extracted text with your current draft. For a PDF, use **Recognize Text…** to run recognition again and choose a page or change its orientation if needed.

Open the recognized text in the file preview to check the result. Where **Review uncertain numbers** is available, Moose shows the part of the source image behind the reading. Check it before relying on the number.

## Create a document

Use **Create Document** beside the message box to ask for a file you can open and save:

1. Select a provider and model, then finish or stop any active response.
2. Choose **Create Document** and enter a **Document Name**, or leave the name for Moose to choose from the content.
3. Choose a **File Format** and describe what you need. **Report**, **Letter**, **Budget** and **Slides** fill in an example you can change.
4. Choose **Create**. When the answer and file are ready, a document card appears in the chat.

For example, choose **Excel Workbook** and ask for a monthly budget with planned costs, actual costs and totals. Your selected chat model writes the content, and Moose creates the file on your device. With a cloud model or remote Ollama server, the request follows the usual [sharing permissions](@/docs/privacy.md#created-documents-and-exports).

### Use an existing answer

Choose the document button beneath a completed answer, labelled **Create Document from Response**. Pick a name and format, then choose **Create**. Moose builds the file from that answer without asking the model to write it again.

You can also ask for a file in a message, such as "Create a PDF report about our project" or "Prepare an Excel budget". The **Create Document** dialog lets you choose the format directly.

### Choose a format

Moose can create these files:

| Kind | Formats |
| --- | --- |
| Documents | PDF (`.pdf`), Word (`.docx`), OpenDocument Text (`.odt`) |
| Spreadsheets | Excel (`.xlsx`), OpenDocument Spreadsheet (`.ods`), CSV (`.csv`) |
| Presentations | PowerPoint (`.pptx`), OpenDocument Presentation (`.odp`) |
| Text and data | Markdown (`.md`), plain text (`.txt`), HTML (`.html`), JSON (`.json`), XML (`.xml`) |

For spreadsheets, ask for clear column headings and tables. CSV keeps one table; Excel and OpenDocument Spreadsheet can keep multiple tables. For presentations, describe the audience and the slides you need.

### Preview, open and save

The finished document stays with the response. Choose **Preview** to read its contents in Moose, **Open** to use another application, or **Save As…** to save a copy to a location you choose.

The preview shows the content; open the file in an application that supports its format to see the final page, sheet or slide layout.

If an answer stops before the document is finished, choose **Continue** or retry the response. Moose creates the file once the response is complete. If file creation fails, the chat shows the reason and the action you can take next.

## The Files view

Open **Files and Library** from the main menu to browse uploads, library documents and files you've created in chats. **All** shows them together. Use **Library**, **Documents** or **Images** for uploaded files, or **Generated** for created documents.

Search by file name or contents. For generated documents, you can also search by the title of their chat. Their menu offers **Preview**, **Open**, **Save As…** and **Open Chat**. Opening a generated card shows its content preview; **Open Chat** returns to the response that created it, including an earlier answer version. Finish or stop an active response before switching to another answer version.

For uploaded files, you can preview a file, find its original folder, reopen related chats, or attach it to the current chat. The file menu also offers text recognition or image editing when the file supports it.

The document library is searchable locally. Source excerpts and page references help you inspect the material used alongside an answer.

## Export a conversation

Choose **Export** from a conversation's menu, then choose the format and save location:

| Format | Included files |
| --- | --- |
| JSON | Copies of attachments and created documents, plus image requests and their source and output images |
| Markdown | Attachment names and created document names and formats |
| Plain text | Attachment names and created document names and formats |

All three formats include document source excerpts, tool results and web sources. Use **Save As…** on a document card when you want that file on its own. Finish the active response before exporting its conversation.

## Sharing a file with a remote provider

Your document library is stored on your computer. Using a cloud provider or remote Ollama server can send relevant file content to that provider, after approval.

Message permission and file permission are separate. You can review context before sending and reset remembered permissions in Privacy settings. See [Privacy and sharing](@/docs/privacy.md).

## Files and web access

If you enable Web with a compatible local or cloud model, the model can form searches and page requests using the conversation, including attached content. Web asks for separate permission before first use. Search services and visited websites receive those requests, and web results go back to the chat model.

Local Only blocks web tools. You can turn Web off for the current conversation or clear its permissions in **Preferences → Web**. Read [Web permissions](@/docs/privacy.md#web-permissions) before using it with private documents.

Document references and **Web Sources** appear separately beside answers. Web sources show whether the model used a search snippet or read a page. Tool results and sources stay with saved chats, exports and chats continued in a new conversation.
