# password-strength-checker
password = input("Enter your password: ")

if len(password) < 8:
    print("Weak Password! Must contain at least 8 characters.")

elif not any(char.isupper() for char in password):
    print("Weak Password! Add an uppercase letter.")

elif not any(char.islower() for char in password):
    print("Weak Password! Add a lowercase letter.")

elif not any(char.isdigit() for char in password):
    print("Weak Password! Add a number.")

elif not any(char in "!@#$%^&*()_+-=" for char in password):
    print("Weak Password! Add a special character.")

else:
    print("Strong Password! Your password is secure.")
