Int[(a_.+b_.*x_)^m_.*(c_.+d_.*x_)^n_.,x_Symbol] := (GenericRule;
  Int["(a+b*x)^m*(c+d*x)^n",(a+b*x)^m*(c+d*x)^n,x]) /;
FreeQ[{a,b,c,d,m,n},x]

