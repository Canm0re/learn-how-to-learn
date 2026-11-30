now will move to the “instructions” section of the recipe, which describes how to make and store chicken stock. It’s interesting to contrast this section’s text with the more conceptual initial paragraphs. As a form, recipes already involve a somewhat more explicit knowledge structure than you’d find in ordinary prose. This will give us a bit of a scaffold to get started.

**Procedural Knowledge is actionable knowledge, recipes, instructions, processes.**

Prompts here emphasize sequence, steps, and execution.  
Think cooking recipes, software workflows, scientific procedures.  
Amateurs use recipes as crutches. Knowledge Executives use them as training weights. Let's deconstruct the procedure so you never have to look it up again.

We can start by using the cloze-deletion method on the recipe steps, but a wordy prompt can dull concentration.

---

- **Q:**
    
    1. ???
        
    2. Bring to a simmer on low heat (this will take about an hour). We use low heat to produce a bright, clean flavor: at higher temperatures, the stock will both taste and look duller.
        
    3. Lower heat to maintain a bare simmer for an hour and a half.
        
    4. Strain, wait until cool, then transfer to storage containers.
        
- **A.** Combine all the ingredients in a large pot
    

---

… and so on, for each of the four steps.

This is an awfully unfocused prompt. It includes many unimportant details which distract from the knowledge you actually intend to retrieve. In my experience, wordy prompts like these tend to dull my concentration and produce vague, distracted answers

It's better to edit the procedure down to its keywords:

- _slowly bring to a simmer_
    
- _maintain bare simmer for 90m_
    

If you know those phrases, you basically know the procedure. The first and last steps are common sense. After highlighting keywords, prompt-writing feels like playing _Jeopardy_ (phrase it in the form of a question.)

Here’s a better set of questions

---

- **Q.** At what speed should you heat a pot of ingredients for chicken stock?
    
    - **A.** Slowly.
        

---

---

- **Q.** When making chicken stock, what should you do after the pot reaches a simmer?
    
    - **A.** Lower the temperature to a bare simmer.
        

---

---

- **Q.** How long must chicken stock simmer?
    
    - **A.** 90 minutes.
        

---

Procedures can often be broken down into their keywords. What are the important verbs, adjectives, and adverbs? What are the conditions that describe when to move between steps?

**Is the keyword-based approach better than the list-based approach?**

That depends on how important the discrete details are and how intuitive they are for you.

The keyword-based approach emphasizes the individual knowledge components more strongly

which is a good idea if precision is important. Also, I usually find focused questions like these more pleasant to answer.

But if an outline is all you need, then the list approach is probably simpler.

**Explanation-type prompts are also valuable for procedures to avoid rote learning**

---

- **Q.** Why does Andy’s recipe claim we should prepare chicken stock over low heat?
    
    - **A.** For a “brighter, cleaner” flavor.
        

---

Explanation-type prompts are especially valuable when studying procedures:

they can help you avoid rote learning and build a deeper understanding.

> **Rote learning** is when you memorize information by repeating it over and over, without focusing on its meaning or understanding how it connects to other ideas.
> 
> For example:
> 
> Memorizing the multiplication table just by chanting “6×7=42” again and again.

Note that in this particular case, we were only able to traverse one level of “why.” Why low heat? A cleaner flavor, says the recipe. Why does low heat produce a cleaner flavor? It doesn’t say. You might find yourself wondering what “brighter” or “cleaner” really even means.

Writing this prompt revealed a gap in our understanding: how useful! We could dig into this question, but we’ll choose to keep moving for the moment.

## Exercise: How to Store Chicken Stock?

Write prompts representing your understanding of this paragraph:

> This will yield about 1.5 qt. Chicken stock will keep for a week in the fridge or indefinitely in the freezer. Once chilled, there will be a cap of fat on the stock; skim that off before using the stock, and deploy the fat in place of oil or butter in any savory cooking situation.

once you are done you can scroll past this image and see my prompts

![image.png](https://assets.skool.com/f/7b00992f2f734ff28a6bc876162f338e/16f420c8049b4f84b49d9dc3bbaf87882592bd8faf8c4c92b586c7cddcd3249b "image.png")

---

- **Q.** 2 lbs of chicken bones yields roughly how many quarts of stock?
    
    - **A.** 1.5 qt.
        

---

---

- **Q.** How long will chicken stock keep in the fridge?
    
    - **A.** A week.
        

---

---

- **Q.** Once chilled, what should I do before I use a fresh batch of chicken stock?
    
    - **A.** Remove the cap of fat.
        

---

---

- **Q.** What should I do with skimmed fat from chicken stock?
    
    - **A.** Keep and use as savory cooking fat.
        

---

---

QUESTIONS

---

- Simple procedures can be mechanically translated into a single set of prompts by treating the steps like a {{list}}.
    
- To emphasize discrete details of procedures in prompts, what should you identify?→Keywords (important verbs, conditions, adjectives, adverbs, subjects, objects)
    
- What must you know to move between the steps of a procedure?→Conditions/heuristics for when to stop doing one thing and start doing another.
    
- What should you do when writing prompts about provisional knowledge?→Frame the prompt tentatively (e.g. through caveats, phrasing)

---

## Resources

- [Flashcards](https://v0-remix-of-flashcard-link-generato.vercel.app/practice?data=eyJ0aXRsZSI6IjYgUHJvY2VkdXJhbCBLbm93bGVkZ2U6IEhvdyB0byBEbyBUaGluZ3MiLCJjYXJkcyI6W3sicXVlc3Rpb24iOiJTaW1wbGUgcHJvY2VkdXJlcyBjYW4gYmUgbWVjaGFuaWNhbGx5IHRyYW5zbGF0ZWQgaW50byBhIHNpbmdsZSBzZXQgb2YgcHJvbXB0cyBieSB0cmVhdGluZyB0aGUgc3RlcHMgbGlrZSBhIHt7bGlzdH19LiIsImFuc3dlciI6IlNpbXBsZSBwcm9jZWR1cmVzIGNhbiBiZSBtZWNoYW5pY2FsbHkgdHJhbnNsYXRlZCBpbnRvIGEgc2luZ2xlIHNldCBvZiBwcm9tcHRzIGJ5IHRyZWF0aW5nIHRoZSBzdGVwcyBsaWtlIGEge3tsaXN0fX0uIiwiaXNDbG96ZSI6dHJ1ZX0seyJxdWVzdGlvbiI6IlRvIGVtcGhhc2l6ZSBkaXNjcmV0ZSBkZXRhaWxzIG9mIHByb2NlZHVyZXMgaW4gcHJvbXB0cywgd2hhdCBzaG91bGQgeW91IGlkZW50aWZ5PyIsImFuc3dlciI6IktleXdvcmRzIChpbXBvcnRhbnQgdmVyYnMsIGNvbmRpdGlvbnMsIGFkamVjdGl2ZXMsIGFkdmVyYnMsIHN1YmplY3RzLCBvYmplY3RzKSIsImlzQ2xvemUiOmZhbHNlfSx7InF1ZXN0aW9uIjoiV2hhdCBtdXN0IHlvdSBrbm93IHRvIG1vdmUgYmV0d2VlbiB0aGUgc3RlcHMgb2YgYSBwcm9jZWR1cmU_IiwiYW5zd2VyIjoiQ29uZGl0aW9ucy9oZXVyaXN0aWNzIGZvciB3aGVuIHRvIHN0b3AgZG9pbmcgb25lIHRoaW5nIGFuZCBzdGFydCBkb2luZyBhbm90aGVyLiIsImlzQ2xvemUiOmZhbHNlfSx7InF1ZXN0aW9uIjoiV2hhdCBzaG91bGQgeW91IGRvIHdoZW4gd3JpdGluZyBwcm9tcHRzIGFib3V0IHByb3Zpc2lvbmFsIGtub3dsZWRnZT8iLCJhbnN3ZXIiOiJGcmFtZSB0aGUgcHJvbXB0IHRlbnRhdGl2ZWx5IChlLmcuIHRocm91Z2ggY2F2ZWF0cywgcGhyYXNpbmcpIiwiaXNDbG96ZSI6ZmFsc2V9XX0)