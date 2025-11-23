# ☕ Barista Agent Testing Prompts

Here are some questions and commands you can say to test your AI Barista Agent.

## 🟢 Basic Ordering
- "Hi, I'd like to order a coffee."
- "Can I get a latte, please?"
- "I want a cappuccino."
- "Do you have cold brew?"

## 📏 Specifying Size
- "Make it a medium."
- "I'll take a large."
- "Small, please."
- "Extra large."

## 🥛 Milk Options
- "With oat milk."
- "Almond milk, please."
- "Just regular whole milk."
- "Skim milk."
- "No milk, black."

## 🎯 Extras & Customizations
- "Add an extra shot of espresso."
- "Can you add vanilla syrup?"
- "With whipped cream and caramel."
- "No sugar."
- "Add cinnamon."

## 👤 Providing Name
- "My name is Alice."
- "It's for Bob."
- "Call me Charlie."

## 🔄 Complex/Combined Requests
- "I'll have a large oat milk latte with vanilla."
- "Can I get a medium cappuccino with skim milk and no sugar?"
- "I want an extra large cold brew with almond milk and caramel for David."

## ❓ Questions about the Order
- "What do I have so far?"
- "Can you repeat my order?"
- "What's the status of my order?"

## 🧪 Edge Cases (Testing Robustness)
- "I want a tea." (Should handle gracefully if not in menu, or default to closest)
- "I want a huge coffee." (Testing size understanding)
- "With chocolate milk." (Testing milk understanding)
