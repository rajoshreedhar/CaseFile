# SOME INNOVATIONS WE CAN DO

- You prove your theory in your own words. No multiple-choice accusation at the end. The player writes their theory: "The butler poisoned the tea because he was being blackmailed." NLI checks 
  each claim against the real solution and the evidence the player has found. The game can respond with something like "Your motive is right, but you can't prove the means yet."

- Characters gossip. If you tell suspect A about the glove you found, suspect B may hear about it later and change their story. The order you question people in becomes a strategy.            
  
- A new mystery every playthrough. Generate the case itself (killer, motive, timeline, who knows what), and run a logic solver to make sure it has exactly one solvable answer. An LLM then only
  writes the dialogue on top. You get replayability that hand-written mysteries can't match, and the logic never breaks.

- Contradictions you can catch. Each suspect keeps a record of what they've claimed. Liars have to stay consistent with their lie, but they can slip when stressed. The player catches them by  
  pointing out conflicts: "You said you were in the pantry, but the cook says it was locked."
  → An encoder model fine-tuned for NLI (natural language inference: deciding whether one statement supports or contradicts another) checks this. ModernBERT is good at that task. This is Ace     
  Attorney's "present evidence" mechanic, but with free text.

- How you ask matters. ModernBERT classifies your tone (accusatory, empathetic, flattering, threatening), not just your question. Each character reacts differently:
• The nervous maid shuts down if you're aggressive.
• The arrogant lord slips up if you flatter him.

Stress builds over the conversation, and at high stress characters let things slip. Interrogation becomes a skill.

- You can bluff. "Your wife already told me everything." The character checks this against what they actually know about the wife. If she really could have told you, they might crack. If the  
bluff is impossible, they catch you, and lose trust in you.
