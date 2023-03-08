# Projects

Administrators can create projects and edit their picture, URL, short and extended descriptions. The extended description appears only on the project's page. Projects can be inactivated to remove them from the default, public overview page.

![projects_admin](https://github.com/ecomontec/ecoSound-web/blob/master/docs/images/projects_admin.png "Projects administrative interface")

On the project page, a Leaflet-based map with Openstreetmaps base layer displays the sites entered for the corresponding project.

# Users

Administrators and project managers can create users and edit their ORCID, email, role (user/administrator), password and status (active/inactive) as well as the color of their tags. The privileges of users for single collections can be set up here (list icon button), and users can be given privileges for managing projects to become project managers. The recordings and collections created/uploaded by users will receive an ORCID badge (if specified) linking to the public profile of the corresponding user.

![users_admin](https://github.com/ecomontec/ecoSound-web/blob/master/docs/images/users_admin.png "Users administrative interface")

# Collections

Administrators and project managers can create collections inside their managed projects and edit their fields (DOI, sphere, description, default view). Collections and/or their tags within can be public (accessible to non-logged in visitors) or closed (accessible to specific users). User access to collections and their tags is determined by the user privileges (see "Users"). The collection table data can be downloaded as a CSV.

![collections_admin](https://github.com/ecomontec/ecoSound-web/blob/master/docs/images/collections_admin.png "Collections administrative interface")

## Collection views

Three different layouts are available to view recordings within collections.

In list view, recordings can be played back directly and some of their meta-data are displayed. It is possible to search for recordings using the text box, which will search across all fields:

![list_view](https://github.com/ecomontec/ecoSound-web/blob/master/docs/images/list_view.png "List view")

In gallery view, recordings are arranged in a grid, displaying their sound name and the label of the logged-in user:

![gallery_view](https://github.com/ecomontec/ecoSound-web/blob/master/docs/images/gallery_view.png "Gallery view")

In timeline view, recordings are arranged on a timeline (on X axis) and grouped by sites (Y axis). The timeline can be zoomed and panned:

![timeline_view](https://github.com/ecomontec/ecoSound-web/blob/master/docs/images/timeline_view.png "Tiemline view")

Note: Recordings can be opened in the player by clicking their thumbnail. It can take long to load large files with several hundreds of MB, even with a fast internet connection.
A Leaflet-based map with Openstreetmaps base layer appears in all views to display the number of recordings at each sampling site.

# Recordings

## Upload

Administrators and project managers can upload recordings ("Upload files" button), or meta-recordings ("Meta-data" button: allows to upload a recordings CSV list) to specific collections. The date and time of a recording can be automatically extracted from the filename when in the format YYYYMMDD_HHMMSS. The recorder and microphone must be specified, and sites, DOI, Creative Commons licence, recording medium and type can be specified. All the recording fields can be edited a posteriori.

The meta-recording or recording is inserted into the database (for recordings, the MP3 preview and PNG spectrogram are created then) after clicking the "Save" button. Recordings will appear in the corresponding collection after some processing time elapsed.

When the recording is a reference audio for a particular species, project administrators can upload the sound file to the respective reference collection or call library (e.g., Primata, Anura, Chiroptera) as for soundscape recordings. If you want to submit a reference call, please contact the administrator of the collection (Anura & Chiroptera: kdarras(at)gwdg.de; Primata: mmarkolf(at)chancesfornature.org).
In a second step, the uploaded recording should be tagged to clearly assign the reference sound to a species within the spectrogram (see “Tags (Annotations)”) below. This two-step procedure allows the annotation of reference calls in focal and soundscape recordings.

![recordings_admin](https://github.com/ecomontec/ecoSound-web/blob/master/docs/images/recordings_admin.png "Recordings administrative interface")

## Spectrogram player

Recordings can be opened in the spectrogram player. Recordings can be played back, navigated, labeled, annotated, downloaded and analysed. Buttons with enabled functions are shown with green shading.

![player](https://github.com/ecomontec/ecoSound-web/blob/master/docs/images/player.png "Spectrogram layer")

### Navigation and visualisation
The spectrogram is the most prominent part of the player. It visualises sound like a music score: time on the X axis, frequency on the Y axis, and amplitude as a color code (black: silent, red: loud). The current default setting is a window size of 1024 for the FFT-derived spectrogram but this can be changed globally (in the user's admin interface) or per recording (using the utilities menu).
If your recording has two audio channels, clicking on the L/R letters left of the main spectrogram switches between the two channels.
The current spectrogram frame, if it only shows a part of the recording, can be shifted with the left and right arrow buttons to the left of the main spectrogram. Any selection of the spectrogram can be zoomed into by clicking the zoom button (magnifying glass icon). By default, the filtering option is enabled (filter icon), which will filter out frequencies outside of the selection (what you see is what you hear).
You can return to the overview by clicking on the spectrogram thumbnail to the bottom left of the main spectrogram.

### Playback
You can click the playback button to listen to the audio. For listening to ultrasound calls, the playback speed slider can be adjusted to artificially make them audible. The red cursor shows the position in the recording and can be dragged to play back from any part.
The playback time of every user for every recording is logged to be able to derive the sampling/listening intensity for each recording.
Continuous playback can be enabled by clicking the circular arrow below the spectrogram, which will shift the spectrogram frame automatically to enable playback until the end of the recording.
By clicking on the reading mode button to the left of the spectrogram (CD icon), several pre-defined and also custom visualisation densities can be selected to standardise spectrogram screening. Playback will be started from the start of the recording, over all frequencies, with continuous playback mode enabled.

### Analysis
Any part of the spectrogram can be selected. The coordinates of the selection are shown inside the text boxes below the spectrogram. These values can be copied (delimited by tabs) with the clipboard button next to them and inserted directly into any spreadsheet for further analysis. The frequency at which the highest sound level is detected can also be copied to the clipboard with the peaks button.
Several alpha acoustic indices (courtesy of [scikit-maad](https://besjournals.onlinelibrary.wiley.com/doi/full/10.1111/2041-210X.13711)) can be selected to analyse any recording or recording part. Indices can be saved, accessed, and exported from the admin interface.

### Tags (Annotation)
Tags appear as boxes overlaid on the spectrogram. Tags can be hidden and displayed using the hide tags button (eye icon) left of the main spectrogram. Only the user's own tags can be seen, but other users can be given viewing privileges to see other user's tags by administrators or project managers.
Three actions appear after clicking tags:
1. edit tag: opens the tag window
2. zoom tag: zooms into the audio within the tag
3. estimate call distance: starts the dedicated call estimation playback, prompts for a distance estimate

Any spectrogram selection can be used to create a tag by clicking on the tag button (tag icon) to the left of the main spectrogram. This, like editing tags, will bring up the following window:

![tag_window](https://github.com/ecomontec/ecoSound-web/blob/master/docs/images/tag_window.png "Tag window")

In the phonies box, any phony (bio-, anthropo-, geo-, unknown) can be selected. As there is no standard classification for sound types yet, sound type input is optional and can be customised. Phony and sound type selections are remembered for the next tag. The species box only appears for biophony tags, you can start typing in the English or Latin name of the animal and choose the corresponding matches from the list of animals that you have uploaded in your ecoSound-web installation. Xeno-Canto and Google images links can be clicked to ascertain identities. Our live instance includes bats, birds, mammals from the IUCN Red List taxonomy.

If you are unsure of the ID, check the box “uncertain”. Species identities can be checked by clicking the Google Images link or the Xeno-Canto link. The frequency and time boxes are automatically filled based on your selection, but the values can be edited manually too after tag creation. During tag creation, the call distance box is greyed out and the value only appears after using the dedicated call estimation function to estimate distances after a standardised playback. The number of individuals is 1 by default but can be changed to any integer value. The call type can be chosen, and comments can be input. The tag window shows the creator and creation time of the tag. A shareable link can be created for each tag by clicking the green sharing icon.

Different sound types appear depending on the chosen taxon.

If the user has reviewing privileges (or is an administrator or project manager), the right pane of the tag window will appear, which allows to confirm, revise, or mark tags as uncertain or for deletion. The user and action are logged in a list. Multiple review actions are allowed per user. Tags that have not yet been reviewed appear with dashed borders.

Tags data can be downloaded as a CSV from the user's admin interface.

### Reference call
If the recording or parts of a soundscape recording is a reference call, the corresponding box can be checked, and the number of individuals, call type, subtype, and species be indicated. (Note that focal recordings have to be uploaded to the respective collection before, see “Uploading recordings” above). The recording is inserted into the database (for creating the MP3 preview and spectrogram) by clicking the "save" button. Reference calls will appear in the corresponding collection after some processing time elapsed. In the future, we aim to implement search queries for assembling reference collections dynamically.

An animal call type is often described with an “Onomatopoeia”, a creation of a word that resembles or imitates the sound (e.g., like “cuckoo”, “squeak”,”hiss”). This is often very subjective and people tend to create new onomatopoeia for existing or already described sounds. In order to avoid never-ending lists of onomatopeias, we prefer the usage of call types describing the behavior or ecology of the species. The call type categories differ among taxa.
 
The available call types of the Primata collection are shown in the table below.
| Call type                 | Short description                                                                                                                                                                      |
|---------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Advertisement - mating    | A call associated with mating activities, should be temporarily close to a mating event                                                                                                |
| Advertisement – territory | A call emitted for territorial defense and advertisement                                                                                                                               |
| Affiliative               | A call emitted during an affiliative interaction                                                                                                                                       |
| Agonistic                 | A call emitted during an agonistic interaction                                                                                                                                         |
|  Alarm                    | A call emitted in alarm context, in response to a predator or disturbance                                                                                                              |
| Begging                   | A call emitted by an infant towards its mother for food or care                                                                                                                        |
|  Contact                  | A call emitted between group members to establish contact                                                                                                                              |
|  Feeding                  | A call emitted in the context of feeding                                                                                                                                               |
| Foraging                  | A call emitted during foraging                                                                                                                                                         |
| Searching                 | A call emitted during searching (other than foraging)                                                                                                                                  |
| Social                    | A call emitted in the context of a social interaction (e.g. if affiliative or agonsistic is not known)                                                                                 |
| Song                      | A call series of repetitive vocal elements. Often exchanged between individuals, and neighboring groups. In practice, this migth be often a duet and involve two or more individuals.  |


### Call distance estimation
Call distance must be filled only after hearing an unfiltered (frequency-wise) version of the call. Otherwise, filtered audio sounds too unnatural so that the distance estimation could be biased. Distance estimation works only by clicking the distance estimation button (horn icon) after the tag is created. This zooms in to the first 30 s of the tag and plays it back over the entire frequency range. In parallel, users should listen to the recording's corresponding sound transmission recording to gauge their own hearing to the location's and microphones' specific sound transmission.
References:
[Darras et al. 2018](https://besjournals.onlinelibrary.wiley.com/doi/full/10.1111/2041-210X.13031)
[Darras et al. 2016](https://www.sciencedirect.com/science/article/pii/S0006320716302452)

Note that for bats, the "distance not estimable" checkbox should be checked. As long as tags have no distance data or not explicitly not estimable distance, they will stand our with an orange shading.