
**# 1111**
**# 1234**
**# 1357**
**# 14710**

<?php
$rows = 4; // Number of rows in the pattern
$colum=3;

for ($i = 0; $i <= $colum; $i++) {
    $num = 1;
   for ($j = 1; $j <= $rows; $j++) {
        echo $num;
        $num=$num+$i;
    }
    
    echo "\n";
   
}
?>
