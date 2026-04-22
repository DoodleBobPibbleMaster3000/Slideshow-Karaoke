# Slideshow Karaoke
An AI-powered presentation generator utilizing text and image generation. Enter a topic, and the program automatically generates slides with text and images.


## How It Works
1. You enter a topic in the terminal
2. The program sends the topic to the HuggingFace text API, which returns slide content as JSON
3. For each slide, an image is generated using the Pollinations.ai image API
4. Everything is compiled into a single HTML file and opened in your browser via a local server(http.server)




## Setup and Running (Development)

1. Prerequisites
- Python 3.13 or higher
- A HuggingFace account with a valid API token

2. Get a HuggingFace Token
- Go to https://huggingface.co/settings/tokens
- Create an account and click "Create a New Token"
- It should be set to Fine-grained and check "Make calls to Inference Providers"
- Copy the token



### 4. Set Your Token
For Windows (PowerShell):
- To run it, type `$env:HF_TOKEN="Name of Token"` in the terminal then re-run again.


## Dependencies
The only dependency you need to install via pip is `requests`
 - do so by typing `pip install requests`

No database is required. No external files are needed.
The only external services used are:
- HuggingFace Router API (requires token):for slide text generation
- Pollinations.ai (no token required): for image generation


## Production

This is a locally run tool using http.server. There is no server to deploy.
Each user runs it on their own machine by following the setup steps above in vscode(atleast thats what I did).
The `.env` equivalent is the `HF_TOKEN` environment variable, and as stated above should NEVER be hardcoded into the script or committed to GitHub. Thats like giving away your password. If accidently leaked, create a new one following the directions above.

## User Documentation

### How to Use
1. Open a terminal
2. Set your HuggingFace token (see how to above)
3. Run the script
4. When prompted, type a topic and press Enter
   - Example topics: `Teenage Mutant Ninja Turtles`, `Apple`, `Banana`
5. Wait for the slides and images to generate (takes give or take 3-4 minutes. Pollination for some reason is very inefficent in this code)
6. Your browser will open automatically with the finished presentation
7. Press Enter in the terminal when you are done to stop the server, and close and repopen terminal to start new prompt.


## Navigating the Presentation

### Arrows
There will be two arrows, Back and Next. Clicking next will enable you to go onto next slide all the way up until the last slide(5) which you cannot go any further. You can click back to revisit slides.

### Count
There will be a count that will show you which slide you are on out of 5 in the top right.


### Troubleshooting

Problem - Fix
- `401 Unauthorized` - Your HF_TOKEN is missing or invalid — regenerate it on HuggingFace |
- `localhost refused to connect` - Port 8080 is in use — the script will automatically try 8081 (Never had an issue where both ports were in use)
- Images not showing - Pollinations may be rate limiting — the script retries automatically
- JSON parse error - Run it again. The AI can occasionally give a bad output
`403 Error` - This should not happen; however, if it does like with the previous HuggingFace image model we used, may have to switch API model(s) and change functions which go along with (for example `generate_image`)
- Less than 5 slides generated - In rare occasions, respone could have been truncated due to lack of tokens when generating. To fix, increase the max_tokens, or run again


## Notes for Future Developers

- `num_slides` at the top of `karaoke.py` controls how many slides are generated
- The text model can be swapped by changing `TEXT_MODEL`. Available models can be found at https://router.huggingface.co/v1/models
- Image size can be adjusted in `generate_image()` by changing the `width` and `height` URL parameters. This can save on memory and shorten generation time ever so slightly.
- The HTML/CSS for the presentation is entirely inside `build_html()` in `karaoke.py`, and creates `presentation.html`
- The local server uses Python's built-in `http.server`, so no Flask or external server needed
- As stated above, if code ever runs into `403 Error`, this could be caused by the model becoming gated(take away access) 
 or it isn't available for a free plan.






