# Three ads from one picture, made by chatting with an AI assistant

A worked example of making static ads through MCP: the prompts, the mistake, the fix and the cost. The first try cost 7 credits and we threw it away. The second cost 5 credits, which is $0.05, and gave three ads you could test against each other.

![Three ads with the same mug picture and three different headlines](images/one-picture.jpg)

> **Who wrote this:** the team behind [ClawAdFlow](https://clawadflow.com), the tool used here. The mug is invented and was never on sale. The method works with any image tool that can give you a picture without text.

## The mistake: three prompts, three different products

We wanted three angles for one product, a sage green travel mug with a cork lid. So we wrote three prompts, one per angle, and let the model draw each scene.

![Three generated scenes where the mug has a different shape and collar each time](images/three-pictures.jpg)

Look at the mugs. One has a blue collar, one has no collar, one has a metal rim. All three prompts described the mug with the same words. A text prompt describes a product. It does not pin it down.

There is a second problem. The picture, the headline and the button all changed at once. If one of these ads did better, we could not say why.

## The fix: one picture, then change the words

1. Make **one** picture with no text in it, and leave room for the copy.
2. Put the headline, supporting line and button on top as real type.
3. Copy the ad and change **only the headline**.

The mug is identical in all three because it is the same picture. The spelling is right because a font draws the letters, not the image model. If one headline does better, the headline is the only thing that changed.

You give something up. The text sits on the picture and never becomes part of the scene, so there is no writing on a wall or a label. For a test ad we think that is a fair trade.

## Do it yourself

### 1. The picture

```text
Make one product picture and no ad text yet.
Scene: one plain matte sage green ceramic travel mug with a natural cork lid,
on a light oak desk, soft morning window light from the left, warm cream wall,
a large calm empty area on one side.
No text, no logo, no blue. Square.
Tell me the price before you run it.
```

"No blue" is there because the first try kept adding blue. When a colour keeps turning up, name it.

**Selling a real product? Use your own photo here.** A generated picture shows a product that looks like yours, and buyers receive the real one.

### 2. The first ad

```text
Use that picture for a static ad, 4:5, copy below the picture.
Headline: One mug for the whole week
Supporting line: Ceramic, cork lid, one hand.
Button: See the mug
Do not render yet. Show me any warnings first.
```

### 3. The variants

```text
Make two variants that change only the headline:
- Still buying paper cups?
- Cork lid, one hand, no drama
Then render all three at 4:5. Stop if it costs more than 3 credits.
```

The spending limit in the last line is worth keeping as a habit whenever an assistant can spend money.

## What it cost

| Step | Credits | Kept? |
|---|---:|---|
| Three separate scenes | 6 | No, the mug changed |
| Three ad copy drafts | 1 | No, see below |
| One picture without text | 2 | Yes |
| Three finished ads | 3 | Yes |
| **Total** | **12** ($0.12) | |

Prices are from 31 December 2026 and can change. The assistant reads out the current price before each step.

## What a person still has to check

- **Claims.** Our brief said nothing about spills. One copy draft came back with "Say Goodbye to Spills!" We never tested that lid, and the mug does not exist. Delete any promise you cannot prove.
- **The product.** Compare the picture with the real item: colour, lid, proportions, number of parts.
- **The result.** We did not run these ads, so we have no click numbers to show you. This guide is about making a clean test and says nothing about which headline wins.

## Prompts to reuse

**Find headlines before you spend anything**

```text
Here is my product: [facts only, no adjectives].
Write six headlines under eight words, each from a different reason to buy:
a daily annoyance, a detail of the product, a moment of use, a comparison with
the old habit, a question, a plain statement.
Use only the facts I gave you. Mark any line that makes a claim I must prove.
```

**Same ad, another language**

```text
Take the ad with the headline "[headline]". Make versions in [languages].
Show me every translated line first. Change nothing else.
```

**Read an ad before you copy its structure**

```text
Read this ad image. List the first thing I notice, the promise, the proof,
the button, and what is missing. Then suggest one test for my own product
that uses the structure and none of the words.
```

**Decide the test before you see results**

```text
I will run these three ads with equal budget. Write down what I am testing,
which number decides it, how long I wait, and what would make the result
unclear. Keep it under 100 words.
```

## Run this example with ClawAdFlow

It is an MCP server, so your assistant does the work. In Claude Code:

```bash
claude mcp add --transport http clawadflow https://clawadflow.com/mcp
```

Then run `/mcp`, choose `clawadflow` and sign in. For the Claude app and other assistants, follow [How to connect](https://clawadflow.com/how-to-connect).

- New workspaces get 100 free credits after you connect Claude or ChatGPT. This whole example, mistakes included, used 12.
- It is a Preview. The team has tested Claude on the web and Claude Desktop live. ChatGPT and Cursor have not been tested by hand yet.
- It never publishes ads and never spends your ad budget.
- The Claude Code plugin with six skills is open source: [ClawAdFlow/clawadflow-marketplace](https://github.com/ClawAdFlow/clawadflow-marketplace).

Something here did not work for you? Open an issue, or write to info@clawadflow.com.

## Licence

Text, prompts and images: [MIT](LICENSE). Use the prompts anywhere, no credit needed.
