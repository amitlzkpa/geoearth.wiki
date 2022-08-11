## Read points

```
function readPoints(inPts) {
  var pts = [];
  var idx = 1;
  while (idx < inPts.length) {
    var secondPt = inPts[idx];
    var firstPt = inPts[idx - 1];

    console.log(firstPt);

    idx++;
  }

  return pts;
}

```
