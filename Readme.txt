    1  cd desktop
    2  mkdir Mabale_IT120_Act1
    3  cd Mabale_IT120_Act1
    4  git init
    5  git config --global user.name "Zen732"
    6  git config --global user.email "kenzenunknown@gmail.com"
    7  touch Profile.txt
    8  touch Education.txt
    9  touch Background.txt
   10  touch Readme.txt
   11  touch Test.py
   12  ls
   13  nano Profile.txt
   14  nano Education.txt
   15  nano Background.txt
   16  nano Test.py
   17  history
   18  nano Readme.txt
   19  git add .
   20  git commit -m "Master"
   21  git checkout -b Mabale_B1
   22  nano Profile.txt
   23  history
   24  nano Readme.txt
   25  nano Readme.txt
   26  git add .
   27  git commit -m "B1 commit with ammends"
   28  git switch master
   29  git checkout -b Mabale_B2
   30  nano Education.txt
   31  history
   32  nano Readme.txt
   33  git add .
   34  git commit -m "B2 ammended"
   35  git switch master
   36  git checkout -b Mabale_B3
   37  nano Backgound.txt
   38  git switch master
   39  cat background
   40  cat background.txt
   41  git switch Mabale_B3
   42  cat background.txt
   43  cat Background.txt
   44  nano Background.txt
   45  rm Test.py
   46  ls
   47  history
   48  nano Readme.txt
   49  git add .
   50  git commit -m "B3 ammended and test.py deleted"
   51  git switch Master
   52  git checkout -b Mabale_B4
   53  rm Test.py
   54  ls
   55  nano Readme.txt
   56  history
   57  nano Readme.txt
   58  git switch master
   59  git switch Mabale_B4
   60  ls
   61  cat readme.txt
   62  git add .
   63  git commit -m "test.py deleted and readme updated"
   64  git switch master
   65  git checkout Mabale_B1 -- Profile.txt
   66  cat Profile.txt
   67  git checkout Mabale_B2 -- Education.txt
   68  cat Education.txt
   69  git checkout Mabale_B3 -- Background.txt
   70  cat Background.txt
   71  git add Profile.txt
   72  git add Education.txt
   73  git add Background.txt
   74  git commit -m "merged Profile/Education/Background.txt from B1-B4 to master"
