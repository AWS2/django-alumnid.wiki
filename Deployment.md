Creem un virtualenv en el que instalarem els mòduls de Django necessaris, entrem dins de la carpeta del nostre projecte i activem el virtualenv.

```
virtualenv my_project
cd my_project
source bin/activate
```

Un cop dins, clonem el repositori i ens fiquem a l'arrel del projecte.

```
git clone https://github.com/AWS2/django-alumnid.git
cd django-alumnid
```

Ara toca instalar el que necessitem de l'arxiu requirements.txt, també tenim que crear l'arxiu 'keys.py', a continuació explicaré com modificar aquest arxiu amb els credencials que ens proporcioni Google.

```
pip install -r requirements.txt
cp -b /{ruta}/django-alumnid/mysite/keysexample.py /{ruta}/django-alumnid/mysite/keys.py
```

Ara que ja està tot instal·lat només ens queda demanar els credencials a Google que són unos codis que permetrà que la nostra aplicació pugui fer el login amb els correus electrònics.

El primer que farem serà anar a la [Google Developers Console](https://console.developers.google.com).

Un cop dins seguirem els següents passos:

1. Seleccionem o creem un projecte
2. Habilitar API -> Google+ API
3. A la secció de la esquerra entrem a "credencials"
4. Crear credencials -> ID de client OAuth -> web
5. Per a probar-ho a local posem a "Origen de javascript autoritzats" -> http://localhost:8000
6. A "URIs de redireccionament autoritzats" -> http://localhost:8000/api/v1/complete/google-oauth2/

Un cop fet aquest pasos et surtirà una pantalla amb els codis que hauràs de guardar ("ID de client" i "secret de client").

El següent que haurem de fer serà posar a la nostra aplicació aquest codis, així que ens hanem al fitxer 'keys.py' que hem creat abans.

Un cop dins modifiquem el contingut de les variables per els codis que ens han donat, a SOCIAL_AUTH_GOOGLE_OAUTH2_KEY posem el "ID de client" i a SOCIAL_AUTH_GOOGLE_OAUTH2_SECRET posem el "secret de client".

Ara ja tenim tot el necessari per executar l'aplicació! Així que només ens queda posar al terminal:

```
python manage.py runserver
```