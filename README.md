# spyder
temp = float(input("saisir un entier"))

if temp < 0:
    print("Il fait glacial")
elif 0 <= temp < 10:
    print("Il fait froid")
elif 10 <= temp < 20:
    print("Il fait doux")
else:
    print("Il fait chaud")
