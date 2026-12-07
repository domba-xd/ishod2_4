# ishod2_4
Ime:Dominik 
Prezime:Spajić

# zadatak 1
git init
git clone https://github.com/domba-xd/ishod2_4.git

# zadatak 3
cd ishod2_4
cd frontend
npm init quasar@latest
cd quasar-project

# zadatak 4
quasar new page ZbrojPage.vue

# zadatak 5
poveznica u kodu:
{ path: 'zbroj', component: () => import('@/pages/ZbrojPage.vue') }

poveznica kao link:
http://localhost:9000/#/zbroj

pokretanje quasar: npx quasar dev

# zadatak 7
npm init -y
npm install express cors body-parser

# zadatak 8
node index.js

Za API POST:
URL:
http://localhost:3000/pozdrav
Podaci poslani:
{
    "ime":"Gargamel"
}
Dobiveni rezultati:
Pozdrav Gargamel

Za API GET:
URL:
http://localhost:3000/pozdrav/Gargamel
Podaci poslani:
/Gargamel
Dobiveni rezultati:
Još jedan pozdrav Gargamel

# zadatak 9
