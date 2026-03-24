# Calculateur-de-Jour
from datetime import datetime, timedelta

# Obtenir la date et l'heure actuelles
now = datetime.now()
print("Date actuelle :", now)

# Calculer la date dans 100 jours et 10 heures
future_date = now + timedelta(days=100, hours=10)
print("Date dans 100 jours et 10 heures :", future_date)
