# Hands-on Lab 2: Experience Production in Coworker

Use Adobe CX Enterprise Coworker to update an AEM page, create an Adaptive Form, and create an Interactive Communication. Allow 25–35 minutes for the exercises available in your environment.

**Verification, December 7, 2026.** The walkthrough was checked against Adobe's documentation. Authenticated tenant run pending.

## Prerequisites

- Access to a non-production AEM Cloud Service author environment with CX Enterprise Coworker and the relevant Experience Production capabilities enabled.
- A test Sites page you can edit. Record its author or publish URL and identify a short line of text to replace.
- For the optional Forms exercises, an onboarded AEM Forms environment and permission to create content in the target folder. Creating an Interactive Communication requires membership in `forms-users`.

## Step 1: Open Coworker from AEM

1. Open your AEM author environment and sign in with your Adobe ID.
2. Select **Ask Coworker** to open Coworker Chat.
3. If the chat asks which environment to use, choose your test author environment. Include the full page URL or author URL in your prompt so Coworker can resolve the target.

If Ask Coworker is missing, check the organization, access, and rollout requirements for your environment. [Access Coworker from AEM](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/agentic-capabilities/overview#access-coworker-from-aem)

## Step 2: Update one Sites page

Replace the placeholder URL and phrases with values from your test page. Give Coworker a single target and a specific change.

> On <test page URL>, replace “Contact our sales team” with “Talk to our product team.” Preserve the rest of the page.

1. Review the proposed scope in Coworker and confirm that it matches the intended page and wording.
2. Follow the review link or open the page in the editor. Review the proposed update and select **Apply changes**, or the equivalent action shown by your editor.
3. Verify the new text and its surrounding content in the editor. Keep the exercise on the test environment.

After verifying a single-page edit, use Adobe’s examples to try supported Content Fragment or bulk update workflows. [Content Update documentation](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/agentic-capabilities/brand-experience/experience-production/content-update)

## Step 3: Create an Adaptive Form

Use Coworker Chat in an environment with AEM Forms onboarded.

> Create an Adaptive Form called “Contact Request Lab” in <AEM author URL> using <test Forms folder>. Add required name and email fields, an optional phone field, and a message field.

Open the returned form link. Verify the fields and required settings in the editor, then check the validation in preview. To explore another documented starting point, attach a sample PDF or provide the path to a PDF or XDP stored in AEM Assets. [Adaptive Forms use cases](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/agentic-capabilities/brand-experience/experience-production/forms-use-cases)

## Step 4: Create and refine an Interactive Communication

Open Coworker Chat and provide a title, a target author environment, and a destination folder for the new communication.

> Create an Interactive Communication named service-record-lab, titled “Service Record Lab,” on <AEM author URL> in <test Forms folder>. Use the default template. Add a section titled “Service details” with blank fields for equipment name, technician, and inspection date.

Review the proposed content and confirm the scope before creation. Open the result in the Interactive Communication Editor. From that editor, select **CoWorker Chat** and ask it to change the label “Technician” to “Assigned technician” in the open communication. Review the updated label and preview the document. [Interactive Communications use cases](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/agentic-capabilities/brand-experience/experience-production/interactive-communication-use-cases)

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Coworker cannot find the content | Open the exact URL under your Adobe ID and verify the environment and path in the prompt. |
| You can open the content but cannot apply the change | Check your authoring permissions and whether the target is editable in that workflow. |
| Coworker proposes a broader change | Narrow the prompt to a single page, field, or section and review the revised proposal. |

## Next lab

[Lab 3: Claude Code skills for AEM development](lab-3-claude-code-skills.md)
