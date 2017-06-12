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

```
IN PROGRESS
```