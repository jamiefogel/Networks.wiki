Welcome to the Networks wiki!



# Syncing files between our computers and RAIS

In my Windows Remote Desktop I have made two of our Dropbox folders accessible on the IPEA remote desktop: `Networks/RAIS_exports` and `Networks/RAIS_imports`. The idea is that anything we want to transfer to IPEA should be saved in `RAIS_imports` and anything we want to transfer from IPEA we should save in `RAIS_exports` on the IPEA remote desktop and then draw from that folder on our own computers. 

There are currently about 10 different directories within `RAIS_exports`, some of which probably need to be cleaned up as we move towards a more integrated workflow. What is most relevant in the short-run is I am placing the earnings panels we will use for the MLE in `RAIS_exports/earnings_panels`, which is where the older Rio 2009--2012 earnings panels are also stored. 

Unfortunately, I currently don't know how to automatically transfer files from the IPEA python server to `RAIS_exports`. A possible solution would be to make one of the directories that is synced between python and Windows accessible on my Mac, but I worry that effectively automatically exporting files from IPEA is a bad idea. 