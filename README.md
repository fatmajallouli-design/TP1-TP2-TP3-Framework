# TP1 – TP2 – TP3 Frameworks de développement (ASP.NET Core MVC)

Fatma Jallouli — GL3, groupe 1 — INSAT





## Location d'un film (opération sur deux bases)
Une location modifie `Movie.IsAvailable` (base CinemaDb) et ajoute un `Rental`
(base CinemaRentalDb). Une transaction ne couvre qu'une seule base : l'opération
n'est donc pas atomique. Elle est sécurisée par :

- **Concurrence optimiste** : `[ConcurrencyCheck]` sur `IsAvailable`. EF génère
  
- **Compensation** : si l'ajout du `Rental` échoue après la mise à jour du
  catalogue, on remet `IsAvailable = true`.
