---
title: 'Email Template Creator: Generate with AI'
deprecated: false
hidden: true
metadata:
  robots: index
---
# Overview

An AI-powered email template creator agent helps marketers create email templates and campaigns faster using generative AI. Instead of starting from a blank canvas, you can describe your intent in natural language and let AI generate an email template that you can further customize using the visual editor.

Use this feature to:

- Generate email copy and layout ideas quickly.
- Experiment with tone, messaging, or CTAs.
- Accelerate campaign creation without writing content from scratch.

This experience is designed to reduce time-to-live while keeping marketers in full control of the final email.

<Callout icon="📘" theme="info">
  #### Private Beta

  Email Template Creator agent is currently released in Private Beta and is available on Pro and Ultimate plans. To access this feature, contact your Customer Success Manager.
</Callout>

# Create Campaign Using Email Template Creator Agent

This section walks through creating an email template with an example to help you understand how the agent fits into your workflow.

Consider an example where you want to create a promotional email announcing a new feature to existing users. To create an email template, perform the following steps:

1. Go to the _Campaigns_ page from the CleverTap dashboard.

2. Select _Email_ from the list of Messaging Channels.

3. Go to the _What_ section and click **Go to Editor**.

4. Select _Drag and Drop_ editor.

   <Image src="https://files.readme.io/268194e9dafcf4c0bf2e2169f992e65fa972c6b50be096a24d5d2f15603dd3f0-Access_Email_Campaign_Agent.gif" align="center" caption="Access Email Template Creator Agent" border={true} />

5. In the AskAI section, enter a prompt that explains what you want to create. For example,

   ```text
   Create a promotional email for a social media platform announcing a new analytics feature for existing customers. Use a friendly but professional tone. Highlight one key benefit and include a clear call-to-action to explore the feature.

<Image src="https://files.readme.io/48aeed6cba8296d549a239a65c1bb25523ecbf56f75611959116b03add906dc1-Campaign_using_Template_Buileder_Agent.gif" align="center" caption="Generate Template Using Email Template Creator Agent" border={true} />

<Callout icon="📘" theme="info">
  #### Template Images in Email Campaign

  Images generated as part of email campaigns count towards monthly image generation limit of 100.
</Callout>

6. Review the generated template and refine the template using follow-up prompts. For example, "Make the tone friendly", "Change the CTA to focus on urgency", and so on.

7. (Optional) Customize the layout in the Email Editor after the template is generated. For example:
- Edit text directly in the visual editor.
- Add or remove sections, images, or buttons.
- Replace AI-generated copy with custom messaging where needed.

Save the generated template to reuse individual sections or the entire template in future campaigns. You can also retrieve any previous version by clicking **Click to restore this version**.

<Image src="https://files.readme.io/f41c4534b925feb27ef6fdea179eb5c9b857dc5cc87917ebd67ffef16bbac2e8-Click_to_restore_version_1.gif" align="center" caption="Click to Restore Version" border={true} />

# Customize Template for Brand Consistency

Email Template Creator agent supports integration with [Brand Kit](/docs/brand-kit) to help you maintain consistent branding across all messages. Using this feature, you can apply pre-defined visual assets, color palettes, and typography to maintain brand consistency across campaign messages.

<Image src="https://files.readme.io/a8d1e54bd1e5d7f2abc905fd8507627f460f83dd71320afda2754ade8c394705-Access_Brand_Kit.png" align="center" caption="Customize Template Using Brand Kit for Brand Consistency" border={true} />

# Manage Generated Templates

All AI-generated templates will be saved under the _Saved Templates_ section of the email editor, and images generated as a part of this process can be accessed via [AI Generated Images Folder](/docs/image-creator).

# Threads

Once you start generating Templates, it automatically saves your sessions under the <img src="https://files.readme.io/a973e47e78d9cb32bf7c2372bc46d90fdb6f8eb16dd6ebaa77a63c2b385438c8-Threads_icon.png" alt="Threads Icon" style={{ verticalAlign: "middle", height: "20px" }} /> panel. Each session is stored as a **thread**, which captures your prompts, refinements, and generated outputs, helping you resume from where you left off without losing context.

<Image src="https://files.readme.io/e18467fe443fb9cfb9105b317084b72c3fa08175240f3a71972d6b8d07a060d1-All_Email_Template_Threads.png" alt="All Threads" align="center" caption="All Threads" border={true} />

### How Threads Work

Threads are scoped to your **Account**, **Agent**, and **User**, ensuring that your history remains personalized and relevant. All threads for your account appear in the **All Threads** popup. A thread becomes the context for your next generation, allowing CleverAI <sup>TM</sup> to remember your prior visual style, brand preferences, or edits. They are not tied to specific campaigns; they persist across multiple campaigns for seamless continuity.

If multiple users from the same account use AI tools, each user sees only their own threads and the latest template generation session that they have participated in.

### Manage Threads

From the **All Threads** view, you can:

- Reopen an older thread to continue generating or editing templates using the same context.
- Review and compare multiple template versions created during that session.
- Restore or reuse previously generated templates without regenerating them.

<Callout icon="💡" theme="default">
#### **Tip**

For subsequent edits, you need not restart a session. You can type your next instruction directly in the chat. For example: _“Make the background blue and add a 50% OFF badge in the corner.”_ The AI will update the existing template while maintaining your brand styling and earlier visual tone.
</Callout>

# Additional Resources

<Cards>
<Card title="Brand Kits" href="/docs/brand-kit" />
<Card title="Image Creator" href="/docs/image-creator" />
<Card title="CleverAI Terms & Disclaimer" href="https://docs.clevertap.com/docs/clevertap-aienabled-feature-disclaimer-terms" />
</Cards>