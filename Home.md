Welcome to the Colonyzer wiki!

Building this package generates a lot of intermediate files and directories.  Analysing the images in the data directory also generates output files that are not under version control.
To carry out a dry run of clearing out all unversioned files and directories from your working copy (remove '-n' argument to irreversibly delete files):

    git clean -f -d -x -n

To register project with PYPI:

	python setup.py register 
	
Once project has been registered, submit updates by:

    python setup.py sdist upload
