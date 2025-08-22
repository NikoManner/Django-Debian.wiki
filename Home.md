# Django-sovelluksen tuotantoympäristö Debianille

Django-sovelluksen tuotantoympäristö poikkeaa sovelluskehityksen aikaisesta ympäristöstö, jossa ei ole riittävää suojausta vihamielistä käyttäjäää ajatellen. Seuraavassa kuvassa on periaatekaavio tuotantoympäristössä käytettävistä palvelimista ja palveluista:

![Tuotantoympäristön periaatekaavio](https://github.com/NikoManner/Django-Debian/blob/main/Docs/Pictures/periaatekaavio.png)


**NGINGX** on web-palvelu, joka toimii edustapalvelimena ja näkyy sekä internet-käyttäjille, että lähiverkon ja langattoman verkon käyttäjille. Django-sovelluksen tietokantana on **PostgreSQL**-tietokantapalvelu, jossa säilytetään sovelluksen muuttuvia tietotaj. **Gunicorn** on web-palvelu, joka luo yhteyden Django-sovellukseen. Käyttäjät muodostavat yhteyden NGINGX-palvelimeen, joka ohjaa liikenteen Gunicorn:lle. Tarvittaessa edustapalvelimella voidaan ottaa käyttöön HTTPS-protokolla, jolloin liikenne työasemien ja palvelimen välillä saadaan salattua. Gunicorn-Django-PostgreSQL-liikenne voidaan jättää salaamatta,koska se tapahtuu ainoastaan koneen sisäisenä liikenteenä.

## NGINGX
NGINGX (Engine-X) on Web- ja välityspalvelin (reverse proxy), jolla voidaan suojata varsinaisia web-palvelimia hyökkäyksiltä tai tehdä kuormituksen tasausta.[Esimerkki NGINGX-palvelimen käyttämises<tä edustapalvelimena](https://github.com/TiViOpetus/Jtuki/wiki)

## Gunicorn
Gunicorn (Green Unicorn) on **WSGI**-palvelin (Web Server Gateway Interface), jonka tehtävävä on ottaa selaimen tai edustapalvelimen sille lähettämät HTTP- tai HTTPS-sanomat ja muuntaa ne Django-sovelluksen ymmärtämiksi funktioiksi. Django luo tätä tarkoitusta varten tiedoston, joka sisältää tarvittavat funktiot. Palvelinta ei kannata käyttää suoraan tuotantopalvelimena, koska siinä ei ole siinä riittävää suojausta. 

## Django
Django on Python-pohjainen kehitysympäristö Web-sovellusten tekemiseen. Django-sovellusta voi ajaa ilman erillistä web-palvelinta. Sovelluskehitysvaiheessa palvelin käynnistetään komennolla `python manage.py runserver`. Sovelluskehityspalvelinta ei saa käyttää tuotantotarkoituksiin, se on vain testaamista ja debugaamista varten.

## PostgreSQL
PostgreSQL on realaatio- ja tapahtumankäsittelytietokantapalvelin, joka tukee useita eri ohjelmointikieliä. Se toimii useiden eri sovellusten tietovarastona ja siihen on saatavilla monia laajenukksia, kuten **PostGIS**, joka on yleisin paikkatietojen käsittelyyn käytetty työkalu.
