def shutdown(choice):
    if choice.lower() == "yes":
        return "Shutting down..."
    elif choice.lower() == "no":
        return "Abort shutting down."
    else:
        return "Sorry."

# Get input from the user
answer = input("Do you want to shut down the computer? (yes/no): ")

# Call the function
print(shutdown(answer))
