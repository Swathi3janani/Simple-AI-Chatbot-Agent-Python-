# Simple AI Bot with Reward System

print("=== Simple AI Chatbot Agent ===")
print("Type 'exit' to stop the bot.\n")

reward = 0

while True:

    # Take user input
    user_input = input("You: ")

    # Exit condition
    if user_input.lower() == "exit":
        print("Bot: Goodbye!")
        break

    # Simple AI Responses
    if "hello" in user_input.lower():
        response = "Hello! How can I help you today?"

    elif "how are you" in user_input.lower():
        response = "I am doing great! Thanks for asking."

    elif "your name" in user_input.lower():
        response = "I am a simple AI chatbot agent."

    elif "good" in user_input.lower():
        response = "Thank you for the positive feedback!"
        reward += 1

    elif "bad" in user_input.lower():
        response = "I will try to improve next time."
        reward -= 1

    else:
        response = "Interesting! Tell me more."

    # Print bot response
    print("Bot:", response)

    # Print reward score
    print("Reward Score:", reward)
    print()
