# Utiliser PostgreSQL et Supabase

Pour notre application déployée, nous aurons besoin d'une base de donnée accessible à partir de notre serveur déployé. Supabase nous offre une bd postgres SQL 100% gratuite et elle est facile à mettre en place et utiliser.

[Supabase](https://www.supabase.com)

:::info
Utilisez simplement votre compte GitHub pour vous connecter
:::

## Créer votre organization

<Row>
  <Column size="8">
    ![Creer le projet](/img/infos/Supabase/supa0.png)
  </Column>
</Row>

Le menu est assez simple..

<Row>
  <Column size="8">
    ![Creer le projet](/img/infos/Supabase/supa0b.png)
  </Column>
</Row>

Une fois qu'on a une organization, on peut la sélectionner et ajouter notre projet

## Créer votre projet
- Suivre les captures d'écran
<Row>
  <Column size="8">
    ![Creer le projet](/img/infos/Supabase/supa1.png)
  </Column>
</Row>
- Choisir un des serveurs suivant
<Row>
  <Column size="8">
    ![Creer le projet](/img/infos/Supabase/supa2.png)
  </Column>
</Row>

## Ajouter la Connection String
- Cliquer sur Connect
<Row>
  <Column size="8">
    ![Creer le projet](/img/infos/Supabase/supa3.png)
  </Column>
</Row>
- Choisir .NET pour la Connection String
<Row>
  <Column size="8">
    ![Creer le projet](/img/infos/Supabase/supa4.png)
  </Column>
</Row>
- Il faut choisir Method: "Session pooler"
<Row>
  <Column size="8">
    ![alt text](/img/infos/Supabase/supa6a.png)
  </Column>
</Row>
- Ajouter la Connection String au projet C# et remplacer le mot de passe

:::warning
Attention, vous avez 2 fichiers appsettings à modifier (MVC + WebAPI)
:::

<Row>
  <Column size="8">
    ![Creer le projet](/img/infos/Supabase/supa6.png)
  </Column>
</Row>
<Row>
  <Column size="8">
    ![Creer le projet](/img/infos/Supabase/supa7.png)
  </Column>
</Row>
- Changer "User Id" pour "Username"
<Row>
  <Column size="8">
    ![Creer le projet](/img/infos/Supabase/supa8.png)
  </Column>
</Row>

## Configurer Entity Framework
- Installer le package Nuget dernière version de 10.0.X (Npgsql.EntityFrameworkCore.PostgreSQL)
<Row>
  <Column size="8">
    ![Creer le projet](/img/infos/Supabase/supa9.png)
  </Column>
</Row>
- Configurer le contexte dans Program.cs pour utiliser la librairie de Postgres

:::warning
Attention, vous avez 2 fichiers Program.cs à modifier (MVC + WebAPI)
:::

<Row>
  <Column size="8">
    ![Creer le projet](/img/infos/Supabase/supa10.png)
  </Column>
</Row>
- Mettre à jour les migrations (On supprime les migrations actuelles)
<Row>
  <Column size="8">
    ![Creer le projet](/img/infos/Supabase/supa11.png)
  </Column>
</Row>
- On ajoute une nouvelle migration

```bash
add-migration Init
```

- On mets à jour la base de données

```shell
update-database
```

## Voir notre BD
- Vous pouvez voir votre BD en ligne directement sur Supabase
<Row>
  <Column size="8">
    ![Creer le projet](/img/infos/Supabase/supa12.png)
  </Column>
</Row>
- Vous pouvez également utiliser pgAdmin qui est l'équivalent pour Postgres de SQL Server Management Studio
<Row>
  <Column size="8">
    ![Creer le projet](/img/infos/Supabase/supa13.png)
  </Column>
</Row>
- Plus d'informations pour utiliser pgAdmin --> [Connecting with pgAdmin](https://supabase.com/docs/guides/database/pgadmin)
