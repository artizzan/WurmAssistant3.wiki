Use ISoundManager to manage, choose and play sound files. For example, a ChooseSound() method will show a user dialog and return a sound chosen by user. 

Sounds are identified by GUID ID, so it's possible to persist that between sessions.

Playing methods return IPlayingSoundHandle, which can be used to control the sound in a rich way (eg. play, pause, resume, change volume).