Designers / Studios / Forms / UI development:
- [Form 1](https://laegna-ai-extended-s-f03n.bolt.host/) and [Form 2](https://toolsmith-testbench.lovable.app/) are based on first task in subfolder of Gfx, to build it for your own link list and about, where you can add/remove items from UI and download results in various languages; links to free deployment analysis and basic implementation time estimations are given.
  - As your needs grow, ***public remix*** feature is enabled for [project 1](https://lovable.dev/projects/02b0dd02-b869-432d-881c-c65636c2b2d7/remix).
    - You clone it;
      - In Chat of you Clone, you describe what you directly add to MCP plugins or this form to allow user to add more features.
      - You can pay bolt.new to create more advanced implementations.

# [Miniature Laegna AI MCP Development Studio](https://ironwright.genvibe.app/) was built by GenVibe based on [second task](https://github.com/tambetvali/LaegnaAI-MCP/blob/main/Gfx/Interactive/InstructionLaegnaMCPStudio.md).
- To properly finish and set it up, might need administrative abilities; send me feedback as well to polish it and fix possible bugs or lacks!

See also:
- [SpiReatonConnector](https://github.com/tambetvali/SpiReatonConnector)

---

***Warning: this content is for programmers, but also for people with limited terminal or script-running capabilities, where this "programming" is not about math skills or advanced semantics - rather, if you know copy-paste, ask and follow direct steps, and can modify the text inside structures without breaking the "{", "}" and other syntax marks and positioning such as indentation - less trivially - is, you can easily get the work done. It's not about neccessarily qualified person, but about some effort, time and common sense of a menthality.***

<br>

<a id="main-content"></a>

![Laegna MCP Cover](Gfx/LaegnaMCPCover.png)

<br>

---

# LaegnaAI-MCP

Laegna AI easy coverage on MCP standard and usage.

## Laegna AI - Model Context Protocol

[LaGOS MCP - Trivia](https://github.com/tambetvali/LaeGOS-AI/tree/main/LaGOS-MCP/Trivia) contains and will contain all updates to most trivial MCP, which makes AI to understand Laegna. United with this repository here, it will document Laegna's own MCP effort, while here I give more general Laegna Introduction to MCP, where Laegna is not theory but also umbrella name for this "tambetvali" package in GitHub and it's associated materials.

MCP is a way to assign an AI a permanent plugin.

We can discriminate two modes:
- Plugin is a ***static tool without login***, such as handheld calculator's counterpart for an AI.
- Plugin is ***connecting your user*** account ***through login***, and inside your tool you can connect more.
- I would also mention:
  - Plugin allows to add accounts:
    - This is a feature currently lacking, for example I cannot easily connect *more* github repos than my own, based on anonymous access and other rights;
      - Yet I can use my github permissions and this is how it's implemented.

We use Laegna simplest trivia as a case example which I tought is the first resonant manual here; more specific manuals go in their own places, but after long analysis I have made sure that when I wrote in "[Document and Deploy AI](https://docu-deploy-ai.lovable.app/)" series about [Perceptron Essentials](https://github.com/tambetvali/LaegnaAIBasics), [Document Collections](https://github.com/tambetvali/LaegnaPracticalAI), and [Fine-Tuning](https://github.com/tambetvali/LaegnaAITraining) - now, what is missing from your document collection, fine-tuning and [chat-inference](https://github.com/tambetvali/LaegnaAIHooksAndBones) abilities, ability to connect this all to an AI through permanent, documented and hard-coded connector is what you are missing; while you can have github accessor for your content, you can also have customized search, image index, any other capability related if you create your MDP plugin:
- [🛠️ Contribute](https://spireason.neocities.org/repos.html) is the short link to these three, listing them as ***AI 1***, ***AI 2*** and ***AI 3***, and you can click it at main console at [SpiReason Home Page](https://spireason.neocities.org/).
- *[Machine Learning](https://github.com/tambetvali/LaegnaAIMLBasics) is the future series, where you have first part; I argue that it has it's own domain.*; indeed you can find more specialized or parallelized AI efforts and materials throughout the repositories, and you should also reach the [Source Code](LaegnaAIExperiments) repository for an AI, which has also essential ideas you can implement on various levels, such as minimal code snippet or advanced system.

***So this document is not a general guide to MCP, but introduction to what you need if you already have Inference set up, your document collection, perhaps also some optional ability to train your AI as a last step but this one is already equal capability to what is described here.***

The most important ability your plugin would have is some of the following capabilities:
- Instruct to use other plugins to interact with yours; for example it could instruct an AI to use GitHub connector and create <yourname> repo with configuration file to remember the configurations you tell it; if you ask to configure your plugin, the initial tool use instruction - and some tools could be pure commands to an AI, a tool could be minimally a document instruction for an AI, such as a skill, similarly to it's personalization through character natural-language text box.
- One can use triggering instructions such as "if user mentions their personal discoveries, call this function to find it's full name and check out the details"; or "if user asks to correct their poetry, check this document to find out their white-listed personal words".
- List the access to your webpages, source code, repositories - in our sense, ***Connect to Document Collections***.
- Give documentation about your document collections, overall purpose of them, authors details, licence, where are the logos and common guidelines or normalizations - advanced feature.
- Give tools which can be used to figure out what to do with other plugins to achieve certain tasks; for example adding something to calendar could trigger instruction about what to do with your Linear project manager if anything at all.
- Give lists of your content with better tagged search, filtering,
  - autogenerating summaries or using your custom sentences;
  - turn them into compact form of AI knowledge.
  - use lists with just a couple of items in single json.
- Document parameters some AI might not notice immediately:
  - Scan your image list and provide them with summary sentences.
  - Provide list of your tables, illustrations, math functions:
    - Accessor to lists and tables.
    - Accessor to chapter structure or file structure, with shortcut codes such as "about://a-thing".
    - Interface to calculators of given mathematical function, where a link and customization to online tool or plugin, or a hand-written instruction is what you minimally need.

For user of existing 4 capabilities - perception basis, inference, document collection, and optionally training or fine-tuning:
- Now they have specialized AI.
- But they need permanent, hard-structured objective and motivation to use them.
- Their plugin, in AI character, can be marked as special and their own; for other users it can be marked in relative context.

Plugin can look to an AI like documentation over such:
- Your primary links - accessor key codes.
  - Your home page.
  - Your repositories, document collections, obsidian or notaku.so links.
  - Both the source if open, and the compiled version in any case; for example your home page and a site where you can search it, download it's source, or other modulation.
- Your name, age, birth, location and other relevant features; you can create a list of zero, one or more authors or related providers, associations or personalities and persons in general.
- Your manifesto.
- Specialized accessors to resources - tables, illustrations, any static or interactive content between your text pages.
  - Specialized accessors to contents, chapters, various indices or appendixes with glossaries, dictionaries and more.
- Your user licence and other usage documents
- Your logos, credentials, slogans, major guidelines of your community, organization or given effort.

It could provide more capabilities as you need, but the primary thing is to have the initial first connector at all.

Let's bring [LaGOS AI MCP connector Trivia](https://github.com/tambetvali/LaeGOS-AI/blob/main/LaGOS-MCP/Trivia/Lagos-Mcp.py) as a basic example made by an AI as some of the shortest possible implementations:

## Metalevel setup - define terms / use libraries

Import some more essential MCP modulus, such as ones containing words like "fast", "easy" or "trivial" in their names; you should also prefer minimalist system up to your task to keep your resources clean:

```python
from fastmcp import FastMCP
```

## Singleton instance - connector to library

Create an instance of your mcp pluglet and name it, for example name could be "lagos-mcp" if it's mcp connector of or to lagos depending on your linguistic context:

```python
mcp = FastMCP("lagos-mcp")
```

## Data

Set up an about box, which is most visible thing for an AI to *understand what it is*, and the following example is idea to how long it should be in general, so that AI can, within it's context window, run many tools at the same time; for more detailed information you need function "About()", not the container right visible:

```python
ABOUT = "Content for Laegna and SpiReason, my science and spirituality. Look for linked applets, apps and paglets which are at different addresses, typically linked in both ways or declared on my sites, and in their own, as belonging to Laegna, SpiReason or their associated content."
```

*Notice this about box is not a core about, but it plays the same special role in our implementation so I made it written once.*

Set up your primary and secondary structure:
- ***MAIN_3*** - first, with your own name, for your primary resources.
- ***SPECIAL_2*** - second, and name it yourself, for your additional resources.
- AI can prioritize or focus.

```python
MAIN_3 = [
    {
        "label": "home",
        "url": "https://spireason.neocities.org/",
        "also": "https://github.com/tambetvali/SpiReasonChristmas2026",
    },
    {
        "label": "collections",
        "url": "https://github.com/tambetvali/",
    },
    {
        "label": "studybook",
        "url": "https://laegna.notaku.site/",
        "also": "https://assorted-canopy-961.notion.site/Laegna-1a575bfc115480a38129e9a9787ab565?pvs=74",
    },
]

SPECIAL_2 = [
    {
        "label": "symbolics",
        "url": "https://spireason.neocities.org/Symbolics/",
    },
    {
        "label": "licence",
        "url": "https://github.com/tambetvali/LaeArve?tab=License-1-ov-file#creative-commons-attribution-noncommercial-sharealike-40-international",
    },
]
```

## Main part

### Initialize

[Flask](https://flask.palletsprojects.com/en/stable/) allows to label functions to become web nodes for a server; MCP connector allows to mark them to become mcp tools; so this line marks next line is a MCP tool:

```python
@mcp.tool()
```

### Declare

Now we define the previously tagged function is "get_main_links", directly served as AI capability like a lambda running from right here, directly to our AI as we set up, compile, serve, connect and finally use the plugin as mandatory work preceding the consistent magic which goes on and provides rigid-structured and static permanent memory to your AI, in your own scope, size and control, enabling all your previous work in document-collecting or fine-tuning (plugin can make sure AI uses the fine-tuned association):

```python
def get_main_links() -> dict:
```

Here, as it was declared to be the tool itself established in it's only function - it could be one of a few or many functions of a tool -, and *@mcp.tool()* label which *preceded* the function declaration and this body which follows, declared this as *entry point* - association with Flask that it also turns functions, selectively, into *entry points* which much behave under it's standards from that point, and in Flask are served to user, but in MCP are served to end point; we can see Flask could be optimized as strongly as MCP, which can use serverless serving methodics:
- It returns the ABOUT - only a json we saw before.
- It returns main_3 and special_2, two jsons we defined.
- It returns all three by their constants in big letters (noticed js does not support constants, but as much they theoretically are, visible should we port this to Go or C or C++).

```python
    return {
        "about": ABOUT,
        "main_3": MAIN_3,
        "special_2": SPECIAL_2,
    }
```

## Head controller - the modulus 1

We declare that it will be automatically executed if user called this program, but not if it's used as modulus, tool or library by another python program:

```python
if __name__ == "__main__":
```

And we command that if it was automatically executed, then the mcp server will be enabled and serve the function declared in this file:

```python
    mcp.run()
```

## Conclusion

This is now able to serve mcp service of your own, connecting to your personal data, document collections, manifestos and other interesting information.

# Serving

You can ask an AI how to serve, under your conditions such as *self-hosted*, *free* or *major provider*, and now here you are already on tracks of continuous use - machine can see immediately based on where it is and what you already have, which are the next step to get exact this thing running as a server, and to connect it;
- it's useful to generate a small webpage where there is some about text and "Connect" button, or buttons for all your platforms (Android, PC, Laptop, Apple / linux-windows-etc.)
- it's useful to RTFM NOW.

This is the current [free server list](https://github.com/tambetvali/LaeGOS-AI/blob/main/StudyBook/freeserverlist.md) by Google AI, [complexity estimation](https://github.com/tambetvali/LaeGOS-AI/blob/main/StudyBook/ToolsFlashintro.md), [source reflection manual](https://github.com/tambetvali/LaeGOS-AI/blob/main/StudyBook/docsexample.py.md) and [LaGOS Example of SetUp](https://github.com/tambetvali/LaeGOS-AI/blob/main/LaGOS-MCP/Trivia/README.md).
