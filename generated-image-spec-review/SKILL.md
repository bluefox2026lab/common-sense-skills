---
name: generated-image-spec-review
description: Judge a generated or revised image against its fixed specification and, where applicable, its registered canonical file. Use when reviewing a new or revised image, when a generator reports that its own check passed, when writing or revising an image-generation prompt for a recurring subject, when drafts of different subjects start to look alike, when checking placed images against canonical files, and before declaring an image settled, adopted, or a set complete, or updating an adoption record.
license: MIT
---

# Generated image spec review

An image is settled only when every fixed item of its specification passes in the actual image, in the view that will be used. A generator's self-check is a claim, not evidence: recheck each fixed item against the image itself.

## Freeze the spec before judging

- Before reviewing a new draft, derive a short fixed-specification checklist from the user's requirements, approved specification, or authorized reference material.
- Cover the relevant subject features, composition, view, shape, placement, colours, and background. For character images, include pose, face, clothing, and gear where applicable.
- Record the specification source and revision where available. Do not invent missing requirements or change fixed acceptance criteria during review without authorization.
- If no requirements, approved specification, or authorized reference exists, ask the user to provide or approve a specification, or give observations only with no pass/fail verdict. If the view that will be used cannot be established, leave the draft unsettled and ask.
- Mark each specification item as fixed or open. Record known defects separately from the specification status.
- For each fixed item, record a verdict of pass, fail, or unverified, with the supporting visual evidence where available.
- Judge specification compliance only against the fixed items. Do not fail a draft over an open item, a difference the specification does not cover, or a matter of taste outside the checklist.
- Keep optional observations and improvement suggestions separate from the acceptance verdict. Do not turn them into new fixed requirements without authorization.
- Treat a generator self check that claims every item passed as unverified data, and recheck each fixed item yourself against the actual image.

## Check the image against the spec

- Inspect the full view and every enlarged or structural-detail view separately, and confirm the same fixed item reads the same way in both.
- Check placement in words a redraw can follow, naming the anchor point, the side, and the extent, rather than accepting a vague claim that the position looks right.
- Check apparent shape illusions caused by diagonal placement, taper, or cropping before calling a straight or symmetrical item correct.
- Establish which view is canonical for the intended use from the approved specification or registered reference. Do not choose a canonical view merely because it gives a more favourable verdict.
- When views disagree, report the discrepancy. Use enlarged or structural-detail views as supporting evidence, but do not let a passing auxiliary view override a failed or unverified fixed item in the image that will actually be used.
- Declare a draft settled only when every fixed item passes in the view that will actually be used, and otherwise name the remaining defect and the single correction line that fixes it.
- When generated text is explicitly reserved by the specification or the user for replacement or retypesetting at a later layout stage, record garbled text as a pending layout defect rather than using it to accept or reject the drawing itself.
- When text content, spelling, legibility, or placement is a fixed requirement of the image that will actually be used, verify it as a fixed item and do not accept the final image while that requirement fails or remains unverified.
- Distinguish approval of the drawing from approval of the finished image or layout.
- If the image contains generated text and neither reservation nor a fixed text requirement is stated, record the garbled text as a known defect and ask which applies. Do not accept it as final text.

## Specify identifying features explicitly

- Define explicit identifying features for recurring subjects and for subjects that must remain distinguishable within a set.
- Include an explicit face specification in every character image prompt, covering contour, expression, apparent age, and role, distinct from the other characters in the same set.
- For non-character subjects, specify the relevant identifying features, such as silhouette, structural details, proportions, markings, or component placement.
- When drafts of different subjects become too similar, revise the defining identifying features first rather than relying on unrelated decorative changes. For characters with generic-looking faces, revise the face specification first instead of changing clothing or props to create the difference.
- Revise only features that are still open. Changing an adopted identifying feature requires authorization.
- Keep the adopted identifying-feature specification with the subject record, including the adopted face specification for characters, so later drafts and variants are judged against it.

## Compare against the canonical file

- Compare the image placed in a document or other final output against the registered canonical file for that subject, and report match, replace, or judgment needed for each placement.
- Identify the intended canonical file and revision using available evidence. If the canonical file cannot be opened or its identity or revision cannot be established, report the placement as judgment needed (unverified) and withhold acceptance.
- Distinguish authorized layout transformations, such as resizing, cropping, or compression, from unauthorized changes. Verify that the placed image preserves all fixed requirements relevant to its intended use.
- Prefer a structural-detail only or detail only canonical file over a combined sheet when the layout needs that view alone. If a canonical extracted image carries frame remnants, prefer a cleaner single image only when its use is authorized and its canonical status can be established.
- Update the adoption record only after the placed image and the canonical file agree, the required verification has passed, and any required approval has been obtained.
- If it is unclear whether approval is required, ask the user.
- List any subject whose final adoption is still unconfirmed instead of reporting the whole set complete.
- If the adoption record cannot be accessed or updated, report the limitation and the intended record change. Do not claim that the record was updated unless the update has been verified.

## Alternatives for better results

- Ask for an enlarged or structural-detail only view when a fixed detail is too small to judge in the full view, rather than endorsing the draft on trust.
- Split a correction into one replaceable sentence per defect so the next draft can change only what failed.
- Specify which previously accepted fixed features must remain unchanged.
- Recheck all fixed items in the revised image before acceptance, including previously passed items. Do not assume that a targeted correction preserved the rest of the image.
- Leave a draft explicitly unadopted and pending when a fixed item cannot be verified from the views provided, and say which view or evidence would settle it.
- If the image or required reference cannot be opened, or the environment cannot visually inspect it, report the limitation and stop the affected acceptance decision.
- Treat insufficient resolution, occlusion, cropping, or missing views as unverified when they prevent a reliable verdict. Do not infer a pass or fail from unavailable visual evidence.
- Do not substitute filenames, metadata, prompts, or generator self-reports for inspection of the actual image.
