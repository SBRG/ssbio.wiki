# Install errors with pip

## libxml library errors

### Error
During `pip install ssbio`: 

    make sure the development packages of libxml2 and libxslt are installed

### Solution
See: http://stackoverflow.com/questions/5178416/pip-install-lxml-error
- For Ubuntu/Debian:

        sudo apt-get install python-dev libxml2-dev libxslt1-dev zlib1g-dev

- For CentOS/Fedora/Red Hat:

        yum install libxslt-devel libxml2-devel

***


# Issues with the Jupyter notebook

## Tips for nglview

These are some tips I gathered on troubleshooting nglviewer in the Jupyter notebook. The easiest thing to do is just make sure everything's fresh and installed correctly...

### Fresh install

- Delete the folders 

        rm -rf ~/anaconda3/share/jupyter/nbextensions/nglview-js-widgets/  # or wherever your python installation is, check /usr/local/share/jupyter/nbextensions or ~/.jupyter/nbextensions
        rm -rf ~/.local/share/jupyter/nbextensions/nglview-js-widgets/ 

- Uninstall any installations of nglview, try multiple times just to be sure 

        conda uninstall nglview 
        pip uninstall nglview 

- Check your installations versions of widgetsnbextension, ipywidgets, and ipython 

        conda list 
        
        widgetsnbextension        3.0.2            py36hd01bb71_1 
        ipywidgets                7.0.3                    py36_1    conda-forge 
        ipython                   6.1.0            py36hc72a948_1 
    
    - ipywidgets version 7 is compatible with widgetsnbextension 3 
    - ipywidgets version 6 is compatible with widgetsnbextension 2 

- Double check if you are having two ipywidgets version (e.g: one installed via pip and one installed via conda)
 
    - To uninstall: 

            conda remove ipywidgets –force 
            pip uninstall ipywidgets 

    - You can just try installing nglview next as it will install ipywidgets as a dependency 

        - Or do: 

                pip install ipywidgets 

        - Or: 

                conda install -c conda-forge ipywidgets 

- Reinstall nglview 

        conda config --add channels conda-forge 
        conda install nglview -c bioconda 

    - Or.. 

            pip install nglview 

- Check your enabled nbextensions 

        jupyter-nbextension list 

- Make sure widgets are enabled 

        jupyter nbextension install widgetsnbextension --py --sys-prefix 
        jupyter nbextension enable --py --sys-prefix widgetsnbextension 
        jupyter-nbextension enable nglview --py --sys-prefix  # or: nglview enable

    - nglview_main seems to be disabled on mine 

- Restart everything

        kill $(pgrep jupyter)
        jupyter notebook 

- Other testing things 

    - Try everything here: https://github.com/arose/nglview/wiki/Q&A 

    - Test if your ipywidgets works 

            import ipywidgets 
            ipywidgets.Text("hello") 


***


# Issues with external software

## Running I-TASSER for a protein sequence

### Error

        exp.dat: Line-XXX is missed !!!!!!

### Explanation

- `I-TASSER4.4/bin/solve` does not run properly on a 64-bit system, giving this error in your I-TASSER output files for a sequence.
- If you try running it (`/path/to/I-TASSER4.4/bin/solve`) manually, you get this error:

        ./solve: /lib/ld-linux.so.2: bad ELF interpreter: No such file or directory

### Solution 1

- Try installing 32-bit libraries according to [this link](http://www.howtodoityourself.org/how-to-fix-libld-linux-so-2-bad-elf-interpreter-no-such-file-or-directory.html)

### Solution 2

- Download this executable: [solve](https://zhanglab.ccmb.med.umich.edu/bbs/sites/default/files/solve.pdf), obtained from [here](http://zhanglab.ccmb.med.umich.edu/bbs/?q=node/57).
- Rename it from `solve.pdf` to `solve`
- Replace `I-TASSER4.4/bin/solve` with the new file, and try running:

        ./solve

- If you get this error you also might want to [install STRIDE from source](https://github.com/nmih/ssbio/wiki/Software-Installations#stride).

### Sources

1. Troubleshooting: http://zhanglab.ccmb.med.umich.edu/bbs/?q=node/3464#comment-3089
2. Fixed solve: http://zhanglab.ccmb.med.umich.edu/bbs/?q=node/57#comment-181
3. STRIDE: http://zhanglab.ccmb.med.umich.edu/bbs/?q=node/3760#comment-3617