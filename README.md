# password-strength-analyzer
A Python-based tool that evaluates password strength and provides security recommendations.
import string
from getpass import getpass


def analyze_password(password):
    score = 0
    feedback = []

    # Check password length
    if len(password) >= 12:
        score += 2
    elif len(password) >= 8:
        score += 1
        feedback.append("Use at least 12 characters.")
    else:
        feedback.append("Password is too short.")

    # Check character variety
    checks = [
        (any(c.isupper() for c in password),
         "Add uppercase letters."),
        (any(c.islower() for c in password),
         "Add lowercase letters."),
        (any(c.isdigit() for c in password),
         "Add numbers."),
        (any(c in string.punctuation for c in password),
         "Add special characters.")
    ]

    for passed, message in checks:
        if passed:
            score += 1
        else:
            feedback.append(message)

    # Check for common passwords
    common = ["password", "123456", "qwerty", "admin"]

    if any(word in password.lower() for word in common):
        score = max(0, score - 2)
        feedback.append("Avoid common password patterns.")

    # Determine strength rating
    if score <= 2:
        strength = "Weak"
    elif score <= 4:
        strength = "Moderate"
    elif score == 5:
        strength = "Strong"
    else:
        strength = "Very Strong"

    return strength, feedback


def main():
    print("=== Password Strength Analyzer ===")
    password = getpass("Enter a sample password: ")

    strength, feedback = analyze_password(password)

    print(f"\nEstimated strength: {strength}")

    if feedback:
        print("\nRecommendations:")
        for item in feedback:
            print(f"- {item}")
    else:
        print("All basic complexity checks passed.")


if __name__ == "__main__":
    main()
