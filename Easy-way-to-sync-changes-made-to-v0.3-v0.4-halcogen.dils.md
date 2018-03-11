# Modify halcogen.dil from either platform-obc-v0.3/ or platform-obc-v0.4/
# For example, say platform-obc-v0.4/halcogen.dil is modified and we want same changes made to platform-obc-v0.3/halcogen.dil

# First create the diff
git diff -- *.dil > dil_diff
# Apply the diff to the other halcogen.dil
patch -p1 platform-obc-v0.3\halcogen.dil .\dil_diff
# Double check changes to make sure it worked right (it should)
git diff -- *.dil
# Make further modifications using halcogen gui as needed