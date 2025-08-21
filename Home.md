# Django-sovelluksen tuotantoympäristö Debianille

Django-sovelluksen tuotantoympäristö poikkeaa sovelluskehityksen aikaisesta ympäristöstö, jossa ei ole riittävää suojausta vihamielistä käyttäjäää ajatellen. Seuraavassa kuvassa on periaatekaavio tuotantoympäristössä käytettävistä palvelimista ja palveluista:

![Tuotantoympäristön periaatekaavio](https://github.com/NikoManner/Django-Debian/blob/main/periaatekaavio.png)


**NGINGX** on web-palvelu, joka toimii edustapalvelimena ja näkyy sekä internet-käyttäjille, että lähiverkon ja langattoman verkon käyttäjille. Django-sovelluksen tietokantana on **PostgreSQL**-tietokantapalvelu, jossa säilytetään sovelluksen muuttuvia tietotaj. **Gunicorn** on web-palvelu, joka luo WebSocket-yhteyden Django-sovellukseen.