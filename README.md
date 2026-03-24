# Calculateur-de-Jour
# Affichez la date actuelle. calculez ensuite la date exacte qu'il sera dans 100 jour et 10h en utilisant datetime.timedelta
from datetime import datetime, timedelta

# Obtenir la date et l'heure actuelles
now = datetime.now()
print("Date actuelle :", now)

# Calculer la date dans 100 jours et 10 heures
future_date = now + timedelta(days=100, hours=10)
print("Date dans 100 jours et 10 heures :", future_date)
