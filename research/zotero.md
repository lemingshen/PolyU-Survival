---
icon: z
layout:
  width: default
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/yE16Xb3IemPxJWydtPOj/getting-started/publish-your-docs
---

# Zotero

<figure><img src="../.gitbook/assets/research/zotero/teaser.png" alt=""><figcaption></figcaption></figure>

[Zotero](https://www.zotero.org/) is a free and open-source reference management software designed to help researchers efficiently collect, organize, annotate, and cite literature. It integrates with web browsers and word processors, enabling seamless import of papers and automatic generation of properly formatted bibliographies in a wide range of citation styles.

## 1. Basic GUI & Functionality

The figure shown below is the main interface of Zotero, _i.e._, the library view.

<figure><img src="../.gitbook/assets/research/zotero/main_GUI.png" alt=""><figcaption></figcaption></figure>

* The left panel displays a set of paper folders. You can freely classify your papers into different collections by creating new folders and dragging the papers into the corresponding folders. You can also use tags to label your papers for better organization.
* The center panel shows the list of papers in the selected folder.
* The right panel provides detailed information about the selected paper.

The following figure shows the detailed GUI when you double-click to read a paper.

<figure><img src="../.gitbook/assets/research/zotero/paper_GUI.png" alt=""><figcaption></figcaption></figure>

* The left panel displays the outline of the paper. In addition, it can also display the annotations you made on the paper.
* The center panel shows the content of the paper. On top of the center panel, there are several useful tools for reading and annotating the paper.
  * The first tool is to highlight the selected text with different colors.
  * The second tool is to underline the selected text with different colors.
  * The third tool is to add sticky notes to any part of the paper.
  * The fourth tool is to add text boxes to any part of the paper.
  * The fifth tool is to add rectangles to any part of the paper.
  * The sixth tool is to add drawings to any part of the paper. It would be better if you use a tablet with a stylus pen to draw.
* The right panel provides detailed information about the paper as well as some third-party plugins you installed.

## 2. Synchronization

Synchronization allows you to access your Zotero library from multiple devices. Before we get started, remember to create a free account on the [Zotero Website](https://www.zotero.org/). Zotero offers two types of synchronization: through Zotero server and through webdrives that support WebDAV protocol. Zotero server only proides 300 MB free storage, which is not enough for most users. Therefore, I recommend using WebDAV protocol to synchronize your Zotero library.

Here is a step-by-step guide on how to set up synchronization through WebDAV protocol using \[InfiniCLOUD]\(\<https://infini-cloud.net/en/), which provides 20 GB free storage.

* Create an account on [InfiniCLOUD](https://infini-cloud.net/en/).
*   After logging in, click "My Page" on the top bar.

    <figure><img src="../.gitbook/assets/research/zotero/click_my_page.png" alt="" width="80%"><figcaption></figcaption></figure>
* Scroll down and find the "Referral Bonus" section and apply my referral code `NVQF4` to get an additional 5 GB free storage.
* Then, find the "Apps Connection" section and turn on app connection. You will see the WebDAV URL, username, and password. Please keep them safe as we will use them later.

<figure><img src="../.gitbook/assets/research/zotero/webdav_setup.png" alt=""><figcaption></figcaption></figure>

* Now, open Zotero settings, find "File Syncing", select "WebDAV" for "Sync attachment files in My Library using", and fill in the WebDAV URL, username, and password you obtained from InfiniCLOUD. Finally, click "Verify Server" to check if everything is correct. If so, click "OK" to finish the setup.

<figure><img src="../.gitbook/assets/research/zotero/webdav_config.png" alt=""><figcaption></figcaption></figure>

* As long as your new device login the same Zotero account and set up the WebDAV synchronization, your Zotero library will be synchronized across all your devices.

## 3. Note Taking

You can also create notes alongside the paper. The notes will also be synchronized among multiple devices.

* Open a paper, click the "note" icon on the right panel and click "+" to create a new note for the paper.
<figure><img src="../.gitbook/assets/research/zotero/add_note.png" alt=""><figcaption></figcaption></figure>

* The note editor supports Markdown, which is a lightweight markup language that uses simple, plain-text syntax to format documents.
<figure><img src="../.gitbook/assets/research/zotero/markdown.png" alt="" width="600pt"><figcaption></figcaption></figure>

{% hint style="success" %}
For more information of Markdown, you may visit the handbook below:
{% embed url="https://www.markdownguide.org/" %}
{% endhint %}

## 4. Zotero Browser Extension

Zotero provides a browser extension that helps you quickly save online paper to your local Zotero library.

* Visit the [Chrome Extension Store](https://chromewebstore.google.com/detail/zotero-connector/ekhagklcjbdpajgpjgmbionohlpdbjgc?hl=en&pli=1) to install the extension.
* When open a paper in your Chrome, you can click the Zotero Connector icon on the top right corner, select an appropriate folder based on your paper classification rules, and click "Done" to save the online paper to your local library.
<figure><img src="../.gitbook/assets/research/zotero/zotero_connector.png" alt=""><figcaption></figcaption></figure>

{% hint style="warning" %}
Make sure the Zotero App is open when you use the browser extension.
{% endhint %}

## 4. Third-Party Plugins

{% embed url="https://zotero-chinese.com/" %}

[Zotero 中文社区](https://zotero-chinese.com/) (in Chinese) provides a list of useful third-party plugins for Zotero. Here, I recommend two plugins that I frequently use.

* [Translate for Zotero](https://github.com/windingwind/zotero-pdf-translate#readme) allows you to translate the selected text in real-time. It supports multiple translation engines, including Google Translate, DeepL, and Youdao. You can choose the one that suits you best in the plugin settings.
* [Better Notes for Zotero](https://github.com/windingwind/zotero-better-notes#readme) enhances the note-taking functionality of Zotero. It provides a markdown editor with syntax highlighting, which makes it easier to take and organize notes.
* [Prism](https://lemingshen.github.io/Prism/) is an AI-powered assistant that turns your entire Zotero library into a searchable knowledge base, allowing you to chat directly with your documents (via LLMs), seamlessly organize your references, and automate your research workflows.

{% hint style="success" %}
This plugin is developed by Leming. Prism is a very powerful plugin that can help you save a lot of time in literature review. I highly recommend it to you!
{% endhint %}