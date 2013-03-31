
If you want to create the noalpha versions of the preview graphics, run this:
```
mkdir noalpha
for f in $(ls *.png)
do
    convert $f -background \#FF00FF -flatten +matte noalpha/$f
done
```