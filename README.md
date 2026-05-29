# -Wicket-v2.0
*A Mad Hatter / London-Inspired Modular Python AI Assistant
by Adam Clark + Maestro • 2026*
✨ Features
LLM Chat (OpenAI GPT fallback): “Converse” naturally—text chatbot fallback if LLM not installed.
Proactive Welcome: Personalized summary when you start—today’s weather, your next event, notes, and a clever British joke.
Persistent Memory: All tasks, notes, and events remembered across sessions in wicket_memory.json.
To-Do List: Add, list, and remove tasks with a British twist.
Calendar: Schedule and list dated events (“event at YYYY-MM-DD HH:MM”).
Quick Notes: Save and see notes with a touch of wit.
Calculator: Math and expressions—just type, e.g., calc 15*7+2.
Web Search: Type search [query] to summon your browser to Google.
Weather (Demo): Type weather [city] for a mock forecast (real API ready for integration).
Jokes: Always original, always at hand.
Analytics: Type stats or analytics for a summary of tasks, questions, notes, and more.
Charming, memorable responses and error handling throughout!
🚀 Getting Started
(Optional for LLM)
Install OpenAI package:
1   pip install openai
 
Export your OpenAI key:
Sh
1   export OPENAI_API_KEY=sk-...   # (Use your OpenAI key)
Run it!
1   python wicket.py
 
(Or whatever you’ve named the script!)
Type help any time for available commands.
🖼️ Sample Session
1Welcome to Wicket v2.0 (Eccentric London AI, 2026) — type 'exit' to bolt!
2Type 'help' for a spot of guidance, any time.
3
4Your Wicket welcome:
5No jaunts or engagements in your diary.
6Atmosphere: Breezy, 53°F
7Your tasks basket slumbers.
8Last note: No margin notes so far.
9Opening jest: Why do programmers prefer dark mode? Because light attracts bugs!
10
11You: todo add polish portfolio
12Wicket scribbles down your to-do: polish portfolio
13
14You: calc 7*8
15In the ledger, that's: 56
16
17You: joke
18Debugging: where you painfully prove your own logic, one print at a time.
19
20You: stats
21Wicket Analytics (tea served upon request):
22- Questions Asked: 0
23- To-dos Created: 1
24- Notes Taken: 0
25- Calendar Entries: 0
26- Jokes Enjoyed: 1
27- Total Interactions: 4
28
29You: exit
30Wicket Analytics (tea served upon request):
31...
32Cheerio from Wicket 🫖
🛠️ How it Works
Wicket saves all info in wicket_memory.json—for persistence across sessions.
Every skill is modular Python. Plug in new skills by adding a class and registering with WicketCore.
OpenAI LLM integration optional, always safe fallback to chat if unavailable.
Proactive summary at startup pulls from your unique usage and content.
English wit and whimsical charm throughout!
License
MIT License. Share, remix, or extend with a spot of tea—just keep the hat on!
About
Developed as a learning, demo, and portfolio project by Adam Clark
Contact: savagetism@icloud.com
Inspired by a love of London, the Mad Hatter’s whimsy, and the power of modular AI.
