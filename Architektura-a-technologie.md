# Architektura a technologie

Projekt je spravovaný Mavenem. Je rozdělen na dva artefakty - backend a frontend - přičemž frontend je závislý na backendu.

**Backend** je dále rozdělen na vrstvy - api, bussiness a dao. api vrstva definuje rozhraní používané frontendem, bussiness vrstva toto rozhraní implementuje a využívá k tomu dao vrstvu, která se stará o persistování dat (JDBC). Jeho api je testováno integračními testy (jUnit).

**Frontend** je webová aplikace, která je responzivní s pomocí nástroje Bootstrap. Využívá architekturu MVC (Spring MVC).

Celý projekt využívá ke správě závislostí dependency injection (Spring IoC).