# HopiestraWebSite Documentations

## Génération d'une entitée

Pour générer une entitée et tous les services s'y rapportant :

    jhipster entity [name]

## Rendre un champ unique

Dans le fichier "added_entity_[name].xml" ajouter la contrainte suivante sur la colonne :

    <constraints nullable="false" unique="true" uniqueConstraintName="[uk_name]" />

Dans l'objet java de l'entity ajouter l'annotation suivante :

    @Column(name = "[name]", nullable = false, unique = true)

## Importer un css

Pour importer un css, il suffit de rajouter un import de celui-ci dans le fichier "vendor.css".

## Sécuriser une API

Sur la classe ou la méthode que l'on souhaite sécuriser : 

    @Secured(AuthoritiesConstants.ADMIN)

## Sécuriser sur Angular

Pour afficher ou non un item en fonction du rôle de l'utilisateur connecté : 

    *jhiHasAnyAuthority="'ROLE_ADMIN'"

## Mettre à jour une entity

1. Edit the json file representing your entity (add/remove field, the syntax is pretty easy, check in the end of the file if is required any change to the general entity properties like 'fieldsContainOneToMany'...), you'll find it in:

    > <jhipster_root_folder>/.jhipster/entityName.json

2. Build the code
    
    > ./mvnw install -DskipTests
    
3. In the root of your project run the command:
    
    > yo jhipster:entity [entityName]
    
NOTE: this command by default overwrite all your manual changes. I recommend to do a commit on a VCS repository before to run this command to eventually revert any not required change.

4. run liquibase diff

   >  ./mvnw liquibase:diff
