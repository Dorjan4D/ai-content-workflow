# AI Content Workflow

What if you could give an AI a link to a brand's Instagram account, a few ideas (or no ideas at all), and have it take care of most of the work involved in creating the next three posts?

I wanted to explore how far this idea could be taken using ChatGPT Work. Rather than asking AI to generate individual images or captions, I designed a workflow that takes it through the whole creative process: understanding a brand, coming up with ideas, planning the content, producing it and checking the results.

The result is a reusable [master recipe](MASTER_RECIPE.md) that guides the AI through this process while giving it the freedom to choose how to carry out individual tasks. It is designed to work across different brands, without requiring the user to be a designer, programmer or experienced prompt engineer.

## What can you do with it?

The workflow creates three Instagram posts per run, which can be a mix of static images, carousels, Stories and Reels, depending on what the user wants and which tools are available.

You could use it to introduce a new product, create educational content, explore ideas for a campaign or simply come up with new posts that fit an existing brand. The goal is to create something the brand could realistically publish next, rather than generic AI-generated marketing content or copies of its previous posts.

You can give the AI detailed creative instructions or leave most of the decisions to it. You can also change your mind along the way, ask for a different concept, adjust the tone of a caption or request changes to the visuals, all in ordinary language.

## Try it yourself

1. Download the [master recipe](MASTER_RECIPE.md) and attach it to a new ChatGPT Work session with the tools needed for research and media production.
2. Tell the AI what you want to create and provide the brand's name or Instagram profile. You can also attach product images, brand guidelines or other references you want it to use.
3. Review the proposed content plan and either approve it or give feedback.
4. Review the generated posts and captions, request any changes and approve the final content for delivery.

If the AI cannot access enough of the brand's Instagram content, you may need to provide links to representative posts or upload some examples yourself. Use only material you are authorized to reuse.

### Example prompts

If you want the AI to take the lead:

> Use the attached master recipe to create three strong Instagram posts for [brand / Instagram profile]. Research the brand, decide what would make sense for its audience and come up with a varied mix of content.

Or, if you already have something in mind:

> Use the attached master recipe to create three Instagram posts for [brand] around our new product launch. I'd like an educational carousel, a product-focused post and an animated Story sequence. Use the attached product images and keep the content consistent with the brand's existing Instagram style.

## How it works

```mermaid
flowchart TD
    A([User brief]) --> B[Research the brand and its Instagram content]
    B --> C[Understand the brand and develop a content plan]
    C --> D{Human review:<br/>Plan approved?}
    D -->|Yes| E[Create media and captions]
    E --> F[AI quality checks and corrections]
    F --> G{Human review:<br/>Drafts approved?}
    G -->|Yes| H([Deliver final posts and captions])

    D -.->|Feedback| C
    G -.->|Feedback| E

    classDef review stroke:#d97706,stroke-width:2px;
    class D,G review;
```

A few things I wanted the workflow to do particularly well:

- **Understand the brand before creating anything.** Learn from its actual social media presence, audience, tone and visual identity, while looking for new creative opportunities.
- **Choose the right tools for the job.** For example, the AI can generate a background, combine it with an authentic product image and use code to render text or animate the composition precisely.
- **Keep the user in control without creating unnecessary work.** The user reviews the proposed plan and the finished drafts, but can also intervene at any other point.
- **Keep track of progress.** The AI records its decisions and progress in a workflow state file, which, together with the recipe and relevant assets, can help it resume a run or revise earlier work without starting over.
- **Check the results.** The workflow encourages the AI to inspect and improve the content rather than simply accept its first output.

## A real-world demonstration

I developed and tested earlier versions of the workflow in ChatGPT Work as part of a recruitment assessment, using **GymBeam Croatia** as a real-world brand.

The main run produced two Instagram carousels, a sequence of three animated Stories and accompanying captions. One of the more interesting aspects was seeing how the AI could independently combine different tools and approaches, including writing and executing Python scripts for image composition, animation and quality checks.

The experiments helped me refine the recipe, particularly around brand research, consistency, execution reliability and human oversight. The final version includes these improvements but has not yet been retested end to end.

The demonstration media is not included here because it incorporates official GymBeam imagery and other third-party brand assets. This was an independent assessment project, not an official GymBeam campaign.

## Where I would take it next

I would like to explore how much better the results could become with more capable AI models and access to professional creative tools. Canva, Photoshop and Adobe Firefly could help with visual design and image editing, while Runway and After Effects could open up more possibilities for video, animation and motion graphics.

These tools could be connected through APIs, plugins, MCP or scripting, depending on what they support. Another interesting direction would be to use real campaign feedback to improve future content and eventually automate more of the publishing process, while keeping the user in control.

## About this repository

This project is currently a natural-language workflow for ChatGPT Work, not a standalone application. The recipe and usage instructions are reusable; production code and media are generated during individual runs as needed. Results depend on the AI model, available tools and source material. The workflow currently prepares content for review and delivery, not automatic publication. The integrations above are ideas for future development.
