function r = taylorSeno (x,n,x0 )
    r = sin (x0);
    for i = 2:n
        if modulo (i,4) == 2
             r+cos(x0)*(x-x0)^(i-1)/factorial(i-1);
        elseif modulo(i,4) == 3
            r = r-sin(x0)*(x-x0)^(i-1)/factorial(i-1);
        elseif modulo(i,4) == 0
            r = r-cos(x0)*(x-x0)^(i-1)/factorial(i-1);
        elseif modulo(i,4) == 1
            r = r+cos(x0)*(x-x0)^(i-1)/factorial(i-1);
            
        end
    end
endfunction



f(t) = r1 + r2cos(w0t)+r3sin(w0t)
f(x) = r1+r2cos(w0t0