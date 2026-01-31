name: newsletter-to-podcast
description: Process a weekly newsletter (or similar content) to generate summaries, infographics, and podcasts using NotebookLM. Validates topics, gathers sources, and organizes outputs locally.
---

# Newsletter to Podcast Skill

This skill processes a newsletter or text input, validates and enriches sources, and uses NotebookLM to generate multimedia outputs (Summary, Infographic, Podcast).

## Workflow

### 1. Setup & Information Extraction
1. **Identify Input**: Get the newsletter content (text, file, or URL) from the user.
2. **Read Author Profile**: Load `references/author_profile.md` to get context about the author and newsletter tone.
3. **Create Output Directory**:
   - Determine the date (from content or current date).
   - Create a directory: `outputs/{Author_Name}_{YYYY-MM-DD}/`.
   - Save the original input content to `outputs/{Author_Name}_{YYYY-MM-DD}/original_input.txt`.

### 2. Source Validation & Gathering
Iterate through the topics/items in the newsletter:
1. **Check for URLs**: Does the item have a valid URL?
   - **Yes**: Verify it's accessible. Add to list of sources.
   - **No**: Use `search_web` to find 2-3 relevant, recent online articles about the topic. Add these URLs to the list of sources.
2. **Save Sources**: Create `outputs/{Author_Name}_{YYYY-MM-DD}/sources.txt` listing all validated and discovered URLs.

### 3. NotebookLM Integration
Use the `notebooklm` MCP tools to process the content.

1. **Create Notebook**:
   - `notebooklm_notebook_create(title="{Author_Name} Newsletter {YYYY-MM-DD}")`
   - Store the returned `notebook_id`.

2. **Add Sources**:
   - **Author Profile**: `notebooklm_notebook_add_text(notebook_id, text=loaded_author_profile, title="Author Profile")`
   - **Newsletter Content**: `notebooklm_notebook_add_text(notebook_id, text=original_input_content, title="Newsletter Content")`
   - **External URLs**: For each URL in `sources.txt`, call `notebooklm_notebook_add_url(notebook_id, url=URL)`.
     - **Error Handling (Fallback)**: 
       - If `notebooklm_notebook_add_url` fails (returns error status):
         1. Extract the context/text associated with this URL from the original newsletter.
         2. Use `search_web` to find 1-2 relevant, alternative articles for that topic.
         3. Add the *new* URLs to the notebook using `notebooklm_notebook_add_url`.
         4. Log the substitution (Original URL -> New URL) in `outputs/{Author_Name}_{YYYY-MM-DD}/sources_substituted.txt`.

### 4. Generate Outputs
Generate the requested artifacts using NotebookLM.

1. **Summary**:
   - Call `notebooklm_report_create(notebook_id, report_format="Briefing Doc", description="Weekly Newsletter Summary")`.
   - Save the returned artifact link or mention the artifact creation in `outputs/{Author_Name}_{YYYY-MM-DD}/README.md`.

2. **Infographic**:
   - Call `notebooklm_infographic_create(notebook_id, orientation="square", detail_level="detailed", focus_prompt="Create a professional, square infographic. Title: [Date - {Author_Name}]. Content: Summarize ALL main themes and sections from the newsletter text. Style: Professional, clean, high-density information suitable for business presentations.")`.
   - **Note**: If the tool returns a URL, save it to `outputs/{Author_Name}_{YYYY-MM-DD}/Infographic_Link.txt` or embed in README.

3. **Podcast (Audio Overview)**:
   - Call `notebooklm_audio_overview_create(notebook_id, confirm=True, focus_prompt="Generate an engaging podcast discussion about this newsletter. deeply analyze and discuss the author's ({Author_Name}) specific views, predictions, and unique perspective on these topics. Do not just list the news; explore 'What does {Author_Name} think about this?'")`.
   - **Wait**: Poll `notebooklm_studio_status` until the audio generation is complete.
   - **Download**: Retrieve the audio URL/file and save to `outputs/{Author_Name}_{YYYY-MM-DD}/Podcast.mp3` (or similar).

### 5. Finalize
1. Create `outputs/{Author_Name}_{YYYY-MM-DD}/README.md` containing links to all the outputs:
   - Link to the created NotebookLM notebook.
   - Summary of generated assets.
   - List of sources used.
2. Download the all the outputs from step 4 to the output directory.   
3. Notify the user that processing is complete and point them to the output directory.

## Requirements
- `notebooklm` MCP server must be active.
- Internet access for `search_web` and URL validation.
