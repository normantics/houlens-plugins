# 法レンズのClaude向けプラグイン

## 日本語

このプラグインは、Claudeを法レンズにつなぎます。法レンズは、株式会社Normanticsが運営する、AIエージェントの検索と読解に最適化した日本の判例と条文の検索サービスです。

法レンズは、資料と一緒に、次に何を調べるとよいかの手掛かりも返します。そのためClaudeは、届いた資料を読みながら、次の検索や読む箇所を自分で選び、調査を組み立てていけます。あなたは、回答の根拠を原文で確かめられます。

プラグインは、法レンズのMCPサーバ `https://houlens.jp/api/mcp` と、調査の進め方をClaudeに渡すスキルを追加します。スキルは、判決を読んで見つけた事実や言葉から次の検索を作ること、結論の分かれた裁判例を読み比べること、見立てを崩す判決も探すことを、使う道具と一緒に書いています。何を調べ、どの道具を使い、いつ終えるかは、Claudeが決めます。

判決の内容を答えた後に「照らして」と頼むと、Claudeは、回答を判決文と1文ずつ照らし合わせます。判決文と違う内容が伝わる文が見つかると、元の文、直した文、根拠にした判決文の箇所を並べて知らせます。サブエージェントを使えるアプリでは、別のエージェントが照らします。頼まれるまでは行いません。照らすと使用量が増え、社内の評価では、質問から照らし合わせまでを合わせて、質問だけのときの約2倍になりました。この照らし合わせはAIによるもので、専門家の確認の代わりにはなりません。

### houlens.jp へ送る情報

- Claudeがあなたの問いから組み立てるツールの引数。検索の文、判例ID、事件番号、裁判所名、日付、法令名、条番号です。検索の文には、会話の中の語が入ることがあります
- あなたが法レンズにログインして接続を承認したときに発行される、OAuthのアクセストークン

このプラグインは、あなたのパソコンでプログラムを動かさず、データを `houlens.jp` だけへ送ります。法レンズが受け取った情報の扱いと、意味検索に使う外部のサービスは、[プライバシーポリシー](https://houlens.jp/privacy)に書いてあります。

### 利用の条件

利用には、法レンズのアカウントとご契約が必要です。Claudeが最初にツールを使うときに、法レンズへのログインを求めます。接続の案内は https://houlens.jp/connect に、利用規約は https://houlens.jp/terms にあります。

法レンズは、調べるための資料を届けるサービスで、法律相談や個別の判断はしません。最終的な法的判断については、専門家にご相談ください。

## English

This plugin connects Claude to Houlens (法レンズ), a search service for Japanese case law and statutes run by Normantics Inc. Houlens is built for the search and reading done by AI agents. Along with each result, it returns cues for what to look at next, so Claude can choose its next search or the next part of a decision to read and build the research step by step. You can check the grounds of each answer in the source text.

The plugin adds the Houlens remote MCP server at `https://houlens.jp/api/mcp` and a skill on how to carry the research forward. The skill describes building the next search from the facts and wording found in a decision, comparing decisions that came out differently, and looking for the decision that would weaken the current view, along with the tools for each. Claude decides what to look into, which tools to use, and when to stop.

After Claude answers a question about court decisions, you can ask it to check the answer. Claude then compares the answer with the text of the decisions, sentence by sentence. If a sentence says something different from the decision, Claude shows you that sentence, the corrected version, and the passage behind the correction. In apps that support subagents, a separate agent does the comparison. Claude does not run this check unless you ask. The check uses more of your plan: in our evaluation, a question together with its check used about twice as much as the question alone. The check is done by AI and does not replace review by a professional.

### What the plugin sends to houlens.jp

- The tool arguments that Claude builds from your questions: search text, which can include words from your conversation, case IDs, case numbers, court names, dates, law names, and article numbers
- The OAuth access token issued when you sign in to Houlens and approve the connection

The plugin runs no local code and sends data only to `houlens.jp`. How Houlens handles the data it receives, including the external services it uses for semantic search, is described in the [privacy policy](https://houlens.jp/privacy).

### Requirements

You need a Houlens account with an active Houlens contract. Claude asks you to sign in to Houlens the first time it uses a tool. The setup guide is at https://houlens.jp/connect, and the terms of service are at https://houlens.jp/terms.

Houlens provides research material and does not give legal advice. For a final legal judgment, consult a professional.
