**Which atom numbering does PySAGES use?**\
Zero-based numbering. This means that the first atom in your system will be referred to with index 0 in the CV definition.\
For example, a dihedral angle between the 5th, 7th, 9th, and 15th atoms of a system will be defined as:
```
cvs = [DihedralAngle((4, 6, 8, 14))]
```