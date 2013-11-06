### table of contents
* [Organizations](https://github.com/fonzy85vr/retebuonvivere/wiki/_preview#organizations)
* [Media management](https://github.com/fonzy85vr/retebuonvivere/wiki/_preview#media-management)
* [Relations](https://github.com/fonzy85vr/retebuonvivere/wiki/_preview#relations)
* [Posts](https://github.com/fonzy85vr/retebuonvivere/wiki/_preview#posts)
* [Shared calendar](https://github.com/fonzy85vr/retebuonvivere/wiki/_preview#shared-calendar)
* [Interacting, commenting](https://github.com/fonzy85vr/retebuonvivere/wiki/_preview#interacting-commenting)
* [Tools](https://github.com/fonzy85vr/retebuonvivere/wiki/_preview#tools)
* [?Books](https://github.com/fonzy85vr/retebuonvivere/wiki/_preview#books)
* [Home Page](https://github.com/fonzy85vr/retebuonvivere/wiki/_preview#home-page)
* [Linked Open Data](https://github.com/fonzy85vr/retebuonvivere/wiki/_preview#linked-open-data)
* [Gamification](https://github.com/fonzy85vr/retebuonvivere/wiki/_preview#gamification)
* [Development](https://github.com/fonzy85vr/retebuonvivere/wiki/_preview#development)

### Organizations
* content type *organization* **[done]** → [go to the repository][9];
  * as an [organic group][8] **[done]** - each organization of the civil society has one group account;
  * RDF-mapped for the semantic web **[____]**;
    * Schema.org mapping **[done]**;
  * drupal_roles: site administrator, anonimous, authenticated, organization member **[done]**;
  * og_roles: group administrator, group editor (both are organization members) **[done]**.
* content type *proejct* **[done]** → [go to the repository][10] - Group content. Every organization can create projects pages for describing their projects;
  * RDF-mapped for the semantic web **[____]**;
    * Schema.org mapping **[done]**.
* taxonomy vocabulary *organization types* **[____]** - Edit by administrators only;
  * RDF-mapped **[____]**;
  * suggest-a-new term functionality **[____]** - Edit by all users.
* taxonomy vocabulary *categories* **[____]** - Edit by administrators only;
  * RDF-mapped **[____]**;
  * suggest-a-new term functionality **[____]** - Edit by all users.
* section *explore the network* **[done]** → [go to the repository][11] - list of all organizations and projects;
  * taxonomy based filters **[done]**;
  * search funcionality **[____]**.
* section *map* **[____]** - All the organizations and projects located on a map.

### Media management
* Media functions  **[____]** - Manage pictures, videos and files for Organizations, projects, and all content types.

### Relations
* content type *relation* **[done]** → [go to the repository][12] - Group content. Organizations can describe their cooperative relations with other organizations and other projects;
  * RDF-mapped **[____]**;
    * Schema.org mapping **[done]**;
* taxonomy vocabulary *relation types* **[____]** - Edit by administrators only;
  * RDF-mapped **[____]**;
  * suggest-a-new term functionality **[____]** - Edit by all users.
* section *see the graph* **[____]** - Displaying organizations and projects as *nodes* and relations as *ties*, following the graph visualization theory.

### Posts
* content type *post* **[____]** (Group content. Organizations can post *news*, *posts* and *press review articles*;
  * RDF-mapped **[____]**;
    * Schema.org mapping **[____]**;
* ?section *follow the network* **[____]** - Streaming with search and filter funcionalities for all post nodes of all groups.
* ?section *selected outsource information* **[____]** - RSS feeds from sources selected by the network organizations;
  * RSS feeds importing **[____]**;
  * RSS feeds taxonomy based filtering **[____]**.
* ?an alternative to the previous section is a *content follow* functionality coupled with *user dashboard*, in order to allow users to have their personalized "follow the network" section.

### Shared calendar
* content type *event* **[____]** - Group and network content. Organizations can have their own calendar of events and can see the network calendar in order to allow cooperative/collective planning;
  * RDF-mapped **[____]**;
    * Schema.org mapping **[____]**;
  * Organization calendar and events **[____]**;
  * Network calendar **[____]**.
* section *calendar* **[____]** - With filter and search functionality for all events of all organizations.

### Interacting, commenting
* section *discussion forum* **[____]** - Network content.
* content type *poll* **[____]** - Group content.
* content type *question* **[____]** - Network content. For Q&A functionality.
* section *wiki* **[____]** - Network content.

### Tools
* content type *tool* **[____]** - Edit by administrators only. Tools examples: microcredit from local association, fund rising tool from local etical bank, ecc... 
  * Suggest-a-new tool functionality **[____]** - Edit by all members. 
* section tools **[____]** - Useful tools which should spread among all organizations.

### ?Books
* content type *book* **[____]** - Edit by administrators only;
  * Suggest-a-new book functionality **[____]** - Edit by all members;
* section books **[____]**, with books suggested from the civil society organizations for the government of the commons.

### Home page
* section *home* **[____]** - Network content;
  * panel *image slide* **[____]** - starred images from all organizations;
  * panel *last video* - last 3 videos from all organizations;
  * paneel *upcoming events* - next 5 events from all organizations.

### Linked Open Data
Specific documentation for this topic and feature at [Semantic Web Structured data RDF][16] page of [rbv_org wiki][15]. 
* section *SPARQL endpoint* **[____]** - Allow open access of our data in the spirit of linked-open-data.

### Gamification
* Congratulatory message after creating an *event* **[____]** - 'Congratulations! Editing your events in the shared caledar permit cooperative/collective planning. If all organizations do as you did, we'll have more coordination in the events porfolio of the civil society. This equals more audience, more collaborators, more results!'.
* Congratulatory message after creating a *relation* **[____]** - 'Congratulations! The relation you created is visible in the network graph [link to]. If all organizations do as you did, we can be visible as a connected and organized civil society and we can boost our capacity of changing the world better!".
* Congratulatory message after editing *Organization profile* **[____]** - ' '.

### Development
* project *makefile* **[done]** → [go to the repository][5] - Build the website from this makefile.
* project *profile*  **[____]** - Store soft configuration - i.e. taxonomy terms - in profile (in the spirit of code driven development [see README#Development][14].
* commons fields **[done]** → [go to the repository][13] - All the commons fields and taxonomy vocabularies (not terms) in one feature.


[5]: https://github.com/miromarchi/rbv_drupal_make
[6]: https://drupal.org/
[7]: https://drupal.org/project/panopoly
[8]: https://drupal.org/project/og
[9]: https://github.com/miromarchi/rbv_org
[10]: https://github.com/miromarchi/rbv_project
[11]: https://github.com/miromarchi/rbv_view_explore
[12]: https://github.com/miromarchi/rbv_rel
[13]: https://github.com/miromarchi/rbv_com_fields
[14]: https://github.com/fonzy85vr/retebuonvivere#developing
[15]: https://github.com/miromarchi/rbv_org/wiki
[16]: https://github.com/miromarchi/rbv_org/wiki/Semantic-Web-Structured-data-RDF