**Please keep in mind that this list is not complete nor completely updated. But it is a good point to start. If you want to contribute, get in touch with us, write to miro.marchi@gmail.com**.

### table of contents
* [Organizations](https://github.com/fonzy85vr/retebuonvivere/wiki/features#organizations)
* [Media management](https://github.com/fonzy85vr/retebuonvivere/wiki/features#media-management)
* [Relations](https://github.com/fonzy85vr/retebuonvivere/wiki/features#relations)
* [Graphs](https://github.com/fonzy85vr/retebuonvivere/wiki/features#graphs)
* [Posts](https://github.com/fonzy85vr/retebuonvivere/wiki/features#posts)
* [Shared calendar](https://github.com/fonzy85vr/retebuonvivere/wiki/features#shared-calendar)
* [Interacting, commenting](https://github.com/fonzy85vr/retebuonvivere/wiki/features#interacting-commenting)
* [Collaborative editing](https://github.com/fonzy85vr/retebuonvivere/wiki/features#collaborative-editing)
* [Tools](https://github.com/fonzy85vr/retebuonvivere/wiki/features#tools)
* [?Books](https://github.com/fonzy85vr/retebuonvivere/wiki/features#books)
* [Home Page](https://github.com/fonzy85vr/retebuonvivere/wiki/features#home-page)
* [Linked Open Data](https://github.com/fonzy85vr/retebuonvivere/wiki/features#linked-open-data)
* [Gamification](https://github.com/fonzy85vr/retebuonvivere/wiki/features#gamification)
* [Development](https://github.com/fonzy85vr/retebuonvivere/wiki/features#development)

***

* **Priority** is stated after feature title in relative terms: **high**, **normal**, **low**.
* **Scope** of contents is of three types: **network**, **group**, **user** (network contents refer to all organizations, group contents refer only tho the organization group, and user contents refer to user profiles).
* → **Specific documentation** (if present) is linked at each feature section and prefixed by a → symbol.
* If you find something you can and want to **contribute** to, great! Let us know and start. Write me at miro.marchi@gmail.com. We have some mockups, documentation and ideas which are not yet published here.
* There a special issue [next steps][22] where the conversation on what we are doing right now takes place. Comment there if you need to debate something.

***

### Organizations
***

***
→ Specific documentation for this topic and feature in rbv_org submodule's [wiki][15].

* content type *organization* **high** **[done]** → [go to repository][9];
  * as an [organic group][8] **high** **[done]** - each organization of the civil society has one group account;
  * RDF-mapped for the semantic web **low** **[____]**;
     → see [Semantic web - structured data (RDF, RDFa, SPARQL endpoint...)][2] rbv_org wiki page.
    * Schema.org mapping **high** **[done]**;
  * drupal_roles: *site administrator*, *anonimous*, *authenticated*, *organization member* **high** **[done]**;
  * drupal_roles: *network admin* **normal** **[done]** - someone who can resolve conflicts for shared contents, add content with scope = network, add a new organization and add people...;
  * drupal_roles: *organization admin* **normal** **[done]** - only one administrator per Organization;
  * rule *create organization on creating new user with role organization admin* **low** **[____]** - so to automate the process of adding an organization to the network for organization admins.
  * og_roles: *group administrator*, *group editor* (both are organization members, the group administrator is an organization admin) **high** **[done]**.

→ [Display related (panels, view modes...)](https://github.com/miromarchi/rbv_org/wiki/display-related) wiki page

* content type *proejct/activity* **high** **[done]** → [go to repository][10] - Group content. Every organization can create projects pages for describing their projects;
  * RDF-mapped for the semantic web **low** **[____]**;
    * Schema.org mapping **high** **[done]**.
* taxonomy vocabulary *organization types* **high** **[done]** - Edit by administrators only;
  * RDF-mapped **low** **[____]**;
  * suggest-a-new term functionality **normal** **[____]** - All users can edit.
* taxonomy vocabulary *categories* **high** **[done]** - Edit by administrators only;
  * RDF-mapped **low** **[____]**;
  * suggest-a-new term functionality **normal** **[____]** - All users can edit.
* section *explore the network* **high** **[done]** → [go to repository][11] - list of all organizations and projects;
  * taxonomy based filters **high** **[done]**;
  * search funcionality **normal** **[done]** - (Panopoly features).
* section *map* **normal** **[____]** - All the organizations and projects located on a map.

### Media management
***

***
* Media functions **normal**  **[done]** - Manage pictures, videos and files for Organizations, projects, and all content types (Panopoly features).

### Relations
***

***
→ Specific documentation for this topic and feature in rbv_rel submodule's [README][20]

→ and mostly in the **[relation wiki][21]**.

* content type *collaboration* **high** **[done]** → [go to repository][19] - Group content. Organizations can describe their collaborations on projects of other organizations;
  * RDF-mapped **low** **[____]**;
    * Schema.org mapping **high** **[____]**.
* relation type *cooperates with* **high** **[done]** → [go to repository][12] - Relations (built with relation module) are automatically generated from user defined collaborations;
  * rule *auto relation* **high** **[done]** - automatically generate relations from user defined collaborations;
  * RDF-mapped **low** **[____]**;
    * Schema.org mapping **high** **[____]**;
* taxonomy vocabulary *relation types* **high** **[done]** - Edit by administrators only;
  * RDF-mapped **low** **[____]**;
  * suggest-a-new term functionality **normal** **[____]** - All users can edit.
* section *see the network* (or *the graph*) **high** **[done]** → [go to repository][23] - Displaying organizations and projects as *nodes* and relations as *ties*, following the graph visualization theory.

### Graphs
***
Relations should be visible as a network graph using graph theory, network analysis style graphs.
***
* network graphs using d3.js **high** **[done]** → [go to repository][27]
* timeful meshwork graphs **normal** **[done]** → [go to repository][26]

### Posts
***
Allow organization members to post informative content of type post/article/news/update relative to their organization, and to show same kind of content which they post in other social network's organization pages.
These posts should be visible in organization pages and in a specific section "follow the network" with a lot of customization (a kind of news reader).
***
* content type *post* **suspended** **[____]** (Group content. Organizations can post *news*, *posts* and *press review articles*;
  * RDF-mapped **suspended** **[____]**;
    * Schema.org mapping **suspended** **[____]**;
* RSS feeds importing **suspended** **[____]**;
* RSS feeds taxonomy based filtering **suspended** **[____]**.
* widget *social networks* **low** **[____]** - group content. Display organization's social networks widgets (facebook, twitter...).
  → check out [issue 29][25];
* section *follow the network* **suspended** **[____]** - Streaming with search and filter funcionalities for all post nodes of all groups;
  * RSS feeds importing from organization websites **suspended** **[____]**;
  * social network integration **low** **[____]** - stream from social networks like wiser.org, zoes.it, facebook, twitter;
* ?subsection *selected outsource information* **suspended** **[____]** - RSS feeds from sources selected by the network organizations;
  * RSS feeds importing **suspended** **[____]**;
  * RSS feeds taxonomy based filtering **suspended** **[____]**.

### Shared calendar
***

***
* content type *event* **high** **[done]** → [go to repository][24] - Group and network content. Organizations can have their own calendar of events and can see the network calendar in order to allow cooperative/collective planning;
  * RDF-mapped **low** **[____]**;
    * Schema.org mapping **high** **[done]**;
  * Organization calendar and events **high** **[done]**;
  * Network calendar **high** **[done]**.
* section *calendar* **low** **[____]** - With filter and search functionality for all events of all organizations.

### Interacting, commenting
***
We need to offer a useful interacting experience for users. Mainly for organization members and for interested people.
***
* section *discussion forum* **high** **[done]** - Network content.
* ?content type *poll* **suspended** **[____]** - Group content?.
* ?content type *question* **suspended** **[____]** - Network content. For Q&A functionality.
* section *wiki* **suspended** **[____]** - Network content.
* section *FAQ* **suspended** **[____]** - Network content. Edit by administrators only. Forum most active discussions can become FAQs.
* subscription to content **high** **[____]** - user content.  Allow users to subscribe to groups, projects, events, tags and receive email notifications for updates.

### Collaborative editing
***
We should leverage the community, adding a functionality like wikipedia to edit data, for all users. But this is process which should start with the ability to add nodes.
***
* organization members can add a collaboration from an *unexistent* organization to an existent project **high** **[done]** -
* authenticated users can add a collaboration from an unexistent organization to an existent project **normal** **[____]** -
* organization members can add an unexistent project **normal** **[____]** -
* authenticated users can add an unexistent project **normal** **[____]** -
* organization members can edit projects they collaborates to **[high]** **[____]** -

Related issue: [#90](https://github.com/fonzy85vr/retebuonvivere/issues/90) 

### Tools
***
This section is where only network administrators can post content. Content tool should be anything we believe to be very useful as a tool for all organization. E.g. microcredit offered by an organization which should be known as a possibility by all the others,... Tools should have a flag to allow organizations to flag it if they use it.
***
* content type *tool* **suspended** **[____]** - Edit by administrators only. Tools examples: microcredit from local association, fund rising tool from local etical bank, ecc... 
  * Suggest-a-new tool functionality **suspended** **[____]** - All users can edit.
* section tools **suspended** **[____]** - Useful tools which should spread among all organizations.
* flag *using_tool* **suspended** **[____]** - group content. To allow organization to state that they use the tool.
* *tools used* section **suspended** **[____]** - group content. A tab to show used tools.

### ?Books
***

***
* content type *book* **suspended** **[____]** - Edit by administrators only;
  * Suggest-a-new book functionality **suspended** **[____]** - All users can edit;
* section books **suspended** **[____]**, with books suggested from the civil society organizations for the government of the commons.

### Home page
***
The home page should be effective.
***
* section *home* **high** **[done]** - Network content;
  * ?panel *image slide* **suspended** **[____]** - starred images from all organizations;
  * panel *last videos* **suspended** **[____]**- last 3 videos from all organizations;
  * panel *upcoming events* **suspended** **[____]** - next 5 events from all organizations;
  * logo **high** **[done]** .

### Linked Open Data
***

***
→ Specific documentation for this topic and feature at [Semantic Web Structured data RDF][16] page of rbv_org submodule's [wiki][15]. 
* section *SPARQL endpoint* **normal** **[done]** → [go to repository][18] - Allow open access of our data in the spirit of linked-open-data.
* section *linked open data* **normal** **[____]** - Primary link menu and static page to explain what's all this about.

### Gamification
***

***
* Congratulatory message after creating an *event* **normal** **[____]** - 'Congratulations! Editing your events in the shared caledar permit cooperative/collective planning. If all organizations do as you did, we'll have more coordination in the events porfolio of the civil society. This equals more audience, more collaborators, more results!'.
* Congratulatory message after creating a *collaboration* **high** **[____]** - 'Congratulations! The relation you created is visible in the network graph [link to]. If all organizations do as you did, we can be visible as a connected and organized civil society and we can boost our capacity of changing the world better!".
* Congratulatory message after editing *Organization profile* **low** **[____]** - ' '.
* Completeness of nodes **normal** **[____]** -
* Missing organization feature **normal** **[____]** - Organization automatically created should be visible as a missing picture and ask org members to join.

### Development
***

***
→ Specific documentation for this topic in rbv_profile submodule's [wiki][3].

* project *makefile* **high** **[done]** → [go to repository][5] - Build the website from this makefile.
* project *profile* **high**  **[done]** → [go to repository][4] - Store soft configuration (i.e. taxonomy terms, site title, default theme, ...) in profile (in the spirit of code driven development [see README#developing][14].
* commons fields **high** **[done]** → [go to repository][13] - All the commons fields and taxonomy vocabularies (not terms) in one feature.

[2]: https://github.com/miromarchi/rbv_org/wiki/Semantic-Web-Structured-data-RDF
[3]: https://github.com/miromarchi/rbv_profile/wiki
[4]: https://github.com/miromarchi/rbv_profile
[5]: https://github.com/miromarchi/rbv_drupal_make
[6]: https://drupal.org/
[7]: https://drupal.org/project/panopoly
[8]: https://drupal.org/project/og
[9]: https://github.com/miromarchi/rbv_org
[10]: https://github.com/miromarchi/rbv_project
[11]: https://github.com/miromarchi/rbv_view_explore
[12]: https://github.com/miromarchi/rbv_relation
[13]: https://github.com/miromarchi/rbv_com_fields
[14]: https://github.com/fonzy85vr/retebuonvivere#developing
[15]: https://github.com/miromarchi/rbv_org/wiki
[16]: https://github.com/miromarchi/rbv_org/wiki/Semantic-Web-Structured-data-RDF
[17]: https://github.com/fonzy85vr/retebuonvivere/issues/4
[18]: https://github.com/miromarchi/rbv_sparql
[19]: https://github.com/miromarchi/rbv_relpro
[20]: https://github.com/miromarchi/rbv_rel/blob/master/README.md
[21]: https://github.com/miromarchi/rbv_relation/wiki
[22]: https://github.com/fonzy85vr/retebuonvivere/issues/11
[23]: https://github.com/miromarchi/rbv_view_graph
[24]: https://github.com/miromarchi/rbv_event
[25]: https://github.com/fonzy85vr/retebuonvivere/issues/29
[26]: https://github.com/miromarchi/rbv_meshwork
[27]: https://github.com/miromarchi/rbv_network