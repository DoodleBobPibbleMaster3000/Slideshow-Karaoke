# Slideshow Karaoke: generates an AI-made presentation
# Uses HuggingFace for text API and Pollinations.ai for image API


import os
import json
import base64
import time
import requests #only dependency that needs pip
import webbrowser
import http.server
import threading


# All config
num_slides = 5
text_api = "https://router.huggingface.co/v1/chat/completions"
text_model = "meta-llama/Llama-3.1-8B-Instruct:cerebras"
HF_TOKEN = os.environ.get("HF_TOKEN", "")

# Source: https://requests.readthedocs.io/en/latest/user/quickstart/
# The requests library handles HTTP headers as a dictionary
headers={
    "Authorization": f"Bearer {HF_TOKEN}", "Content-Type": "application/json"
}




def generate_slide_text(topic) : 
    # Ask the AI to return JSON for each slide
    print("Generating slide content...")

#promt which will be gived to the api
    prompt = f"""You are a presentation writer.
Return ONLY a JSON array of exactly {num_slides} objects. Each object has: "title": short slide title, "body": 2-3 sentences of content, "imagePrompt": a visual scene description for image generation, no text in image.
No markdown or explanation. Just the raw JSON array."""


    # Source: https://reqbin.com/code/python/m2g4va4a/python-requests-post-json-example
    # Pass JSON data directly using the json= parameter - requests handles serialization automatically
    resp = requests.post(text_api, headers=headers, json={
        "model": text_model,
        "max_tokens": 4000,
        "messages":[
            {"role":"system", "content": prompt},
            {"role": "user", "content": f'Make a 5-slide presentation about: "{topic}"'}
        ]
    })
    resp.raise_for_status()


    raw = resp.json()["choices"][0]["message"]["content"].strip()


    # Strip markdown code fences if the model added them
    if "```" in raw:
        raw = raw.split("```")[1]

        if raw.startswith("json"):
            raw = raw[4:]


    # Grab just the array portion in case theres extra text
    start = raw.find("[")

    end = raw.rfind("]") + 1
    if start != -1 and end > start:
        raw = raw[start:end]


    # Try parsing through. if it fails, trim the last broken item and close the array
    try:
        return json.loads(raw)
    
    except json.JSONDecodeError:
        last = raw.rfind("},")
        
        if last != -1:
            raw = raw[:last + 1] + "]"
        return json.loads(raw)


def generate_image(prompt, num):
    # Fetch an AI image from pollinations image gen model
    print(f"Generating image {num}/{num_slides}...")

    
    #rencodes the prompt so special characters do not break the URL
    #cite, https://requests.readthedocs.io/en/latest/    (This popped up when I searched up how. Helpful? ehhh but I think it's still good to add) - J
    encoded_prompt = requests.utils.quote(prompt)
    url = f"https://image.pollinations.ai/prompt/{encoded_prompt}?width=512&height=512&nologo=true&seed={num}"


    # Retry up to 5 times with increasing delays to avoid rate limiting
    #Utilized claude ai only for the methodology of a for loop to keep running it to avoid the rate limiting. 
    #This was only put into place because pollinations model would return 429 error/too many requests which would crash the image gen script.
    for attempt in range(5):
        try:
            if attempt>0:
                time.sleep(8*attempt)
            resp = requests.get(url, timeout=120)
            if resp.status_code == 200:
                # Source: https://docs.python.org/3/library/base64.html
                # base64.b64encode() encodes bytes to ASCII - embeds the image to file - j
                return base64.b64encode(resp.content).decode("utf-8")
            print(f"  Attempt {attempt + 1} failed ({resp.status_code}), retrying")
        except requests.exceptions.Timeout:
            print(f"  Attempt {attempt + 1} timed out, retrying")

    print(f"  Gave up on image {num}")
    return ""




def build_html(topic, slides):
    total = len(slides)
    cards = []


    for i in range(len(slides)):
        s = slides[i]
        #image as base64 and embeds it into html -jn
        img = f'<div class="img-side"><img src="data:image/jpeg;base64,{s["imageB64"]}" alt=""></div>' if s.get("imageB64") else "" 

        #hidden for first slide(index 0)
        hidden = "" if i == 0 else 'style="display:none"'

        #replaceing the < prevents any error which can have it being read as a html tag
        #cite, https://www.javaspring.net/blog/javascript-string-replace-lt-into/
        #basically exact reverse of what the source did haha - Jn
        title = s.get("title", "").replace("<", "&lt;")
        body = s.get("body", "").replace("<", "&lt;")



        cards.append(f"""
<div class="slide" id="s{i}" {hidden}>
  <div class="slide-header">
    <span class="topic-label">{topic}</span>

    <span class="slide-num">{i + 1} of {total}</span>

  </div>
  <div class="slide-body">
    <div class="text-side">
      <h2>{title}</h2>

      <p>{body}</p>
    </div>
    {img}
  </div>
</div>""")


    slides_html = "\n".join(cards)


    return f"""<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>{topic}</title>

<style>
  *{{ 
    margin: 0; padding: 0; box-sizing: border-box;
  }}
  body {{
    font-family: 'Inter', sans-serif;
    background: #e8e8e8;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 16px;
  }}
  .slide{{
    width:960px;
    height: 540px;
    background: white;
    border-radius: 4px;
    display: flex;
    flex-direction: column;
    overflow: hidden;
  }}
  .slide-header{{
    background: #00BCE3;
    padding: 18px 36px;
    display: flex;
    justify-content: space-between;
    align-items: center;
  }}
  .topic-label {{
    color: white; 
    font-size: 0.8rem;
  font-weight: 600; 
  letter-spacing: 1px;
    text-transform: uppercase;}}

  .slide-num{{
    color: rgba(255,255,255,0.6); 
    font-size: 0.78rem;
    }}

  .slide-body{{
    display: flex; flex: 1; 
    padding: 40px 48px; 
    gap: 36px; 
    align-items: center;}}

  .text-side{{
    flex: 1; display: flex; 
    flex-direction: column; justify-content: center; 
    gap: 18px;}}

  .text-side h2{{
    font-size: 1.75rem;
    font-weight: 700; 
    color: black;
    line-height: 1.25;
    }}
  .text-side p{{font-size:
    1rem;
    color: grey; 
      line-height: 1.75; 
  }}

  .img-side img
{{
  width: 380px; 
  height: 320px; object-fit: cover; 
  border-radius: 6px;
  display: block;}}

  .controls{{
    display: flex;
    align-items:
    center; gap: 12px;}}

  button{{ background: #1a56b0;
    color: white;
    border: none; 
    padding: 9px 24px;
    border-radius: 4px; font-size: 0.9rem; 
    font-family: 'Inter', sans-serif;
    cursor: pointer; }}

  button:hover {{background: #1446a0;}}
  button:disabled {{
    background: grey;
    cursor: default;}}
  #counter {{ font-size: 0.85rem;
    color: #555;
   min-width: 55px; 
   text-align: center; }}
</style>
</head>
<body>


{slides_html}

<div class="controls">
  <button id="btnBack" onclick="goBack()">&#8592; Back</button>
  <span id="counter">1 / {total}</span>
  <button id="btnNext" onclick="goNext()">Next &#8594;</button>
</div>


<script>
var cur = 0, total = {total};

//Only shows the one at index i -jn
function showSlide(i){{
  for (var j = 0; j < total; j++)
    document.getElementById("s" + j).style.display = "none";

    //display only selected slide
    document.getElementById("s" + i).style.display = "flex";

    //update the slide counter
   document.getElementById("counter").textContent = (i + 1) + " / " + total;
  document.getElementById("btnBack").disabled = i === 0;

  //prevents button for next to work on the last slide(5) - jn
  document.getElementById("btnNext").disabled = i === total - 1;
  cur = i;

}}
//allows to go next or back if youre on say slide 3.
function goNext(){{if (cur < total - 1) showSlide(cur + 1);}}
function goBack(){{ if (cur > 0) showSlide(cur - 1);}}


document.addEventListener("keydown", function(e){{
  if (e.key === "ArrowRight") goNext();
  if (e.key === "ArrowLeft") goBack();
}});


showSlide(0);
</script>
</body>
</html>"""




def main():
    print("\nSlideshow Karaoke")
    print("---------------------------")


    topic = input("Topic: ").strip()
    if not topic:
        print("No topic entered.")
        return


    slides = generate_slide_text(topic)

    #other way instead of enumerate: 
    #i=0
    #for s in slides: i +=1
    #used enumerate bc it was cleaner and is supposedly more efficient bc gives both index number and the data
    #cite, https://www.geeksforgeeks.org/python/enumerate-in-python/
    for i, slide in enumerate(slides):
        try:
            slide["imageB64"] = generate_image(slide.get("imagePrompt", topic), i + 1)
        except Exception as e:
            print(f"Image {i + 1} failed: {e}")
            slide["imageB64"] = ""


    html = build_html(topic, slides)

    # Save the presentation next to the script
    script_dir = os.path.dirname(os.path.abspath(__file__))
    output_path = os.path.join(script_dir, "presentation.html")

    with open(output_path, "w", encoding="utf-8") as f:
        f.write(html)


    # Change to script directory before starting the server. Avoids 404 bc http.server is relative to whatever the current directory is when
    #Cite, https://stackabuse.com/serving-files-with-pythons-simplehttpserver-module/
    os.chdir(script_dir)


    # Try port 8080, fall back to 8081 if already in use(for sure better way to implement; however, of it is not broken I'm not going to fix it)- J
    # All data is entered through terminal so http.server is safe to use here. No vital data is being stored in the html file ran on the server so I validate that this is safe to use. - Julian
    #cite, https://docs.python.org/3/library/http.server.html
    try:
        port = 8080
        server = http.server.HTTPServer(("localhost", port), http.server.SimpleHTTPRequestHandler)
    except OSError:
        port = 8081
        server = http.server.HTTPServer(("localhost", port), http.server.SimpleHTTPRequestHandler)


    #daemon=True means the thread dies when the main program exits
    #cite, https://docs.python.org/3/library/threading.html
    thread = threading.Thread(target=server.serve_forever, daemon=True)
    thread.start()


    print("\nOpening presentation...")
    webbrowser.open(f"http://localhost:{port}/presentation.html")


    input("Press Enter to stop\n")
    server.shutdown()




if __name__ == "__main__":
    main()


