# Ranjeet-Sanket-Pranit
Python mini project Voting authentication system

# Simple Voting System

# List of candidates
candidates = {
    1: {"name": "Ranjeet", "votes": 0},
    2: {"name": "Sanket", "votes": 0},
    3: {"name": "Pranit", "votes": 0}
}

# Store voted voter IDs
voted_voters = set()

def show_candidates():
    print("\nCandidates List:")
    for key, value in candidates.items():
        print(f"{key}. {value['name']}")

def vote():
    voter_id = input("\nEnter your Voter ID: ")

    if voter_id in voted_voters:
        print(" You have already voted!")
        return

    show_candidates()
    
    try:
        choice = int(input("Enter candidate number to vote: "))
        if choice in candidates:
            candidates[choice]["votes"] += 1
            voted_voters.add(voter_id)
            print(" Vote cast successfully!")
        else:
            print(" Invalid candidate choice!")
    except ValueError:   #  fixed
        print(" Please enter a valid number!")

def show_results():
    print("\nVoting Results:")
    for value in candidates.values():
        print(f"{value['name']} - {value['votes']} votes")

    #  FIX: Handle tie properly
    max_votes = max(candidates.values(), key=lambda x: x["votes"])["votes"]
    winners = [v["name"] for v in candidates.values() if v["votes"] == max_votes]

    if len(winners) > 1:
        print("\n It's a Tie between:", ", ".join(winners))
    else:
        print(f"\n Winner: {winners[0]}")

def main():
    while True:
        print("\n--- Voting System Menu ---")
        print("1. Vote")
        print("2. Show Results")
        print("3. Exit")

        choice = input("Enter your choice: ")

        if choice == "1":
            vote()
        elif choice == "2":
            show_results()
        elif choice == "3":
            print("Exiting Voting System...")
            break
        else:
            print(" Invalid choice!")

# Run program
main()
