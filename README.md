import random

zahl = random.randint(1, 100)
versuche = 0

print("🎯 Zahlenratespiel")
print("Ich denke an eine Zahl zwischen 1 und 100.")

while True:
    try:
        tipp = int(input("Dein Tipp: "))
        versuche += 1

        if tipp < zahl:
            print("📈 Zu niedrig!")
        elif tipp > zahl:
            print("📉 Zu hoch!")
        else:
            print(f"🎉 Richtig! Du hast {zahl} in {versuche} Versuchen erraten.")
            break

    except ValueError:
        print("❌ Bitte gib eine ganze Zahl ein.")
