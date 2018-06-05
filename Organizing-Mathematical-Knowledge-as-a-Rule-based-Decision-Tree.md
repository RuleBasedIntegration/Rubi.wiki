# A Rule-based Revolution
### Albert D. Rich, Originator of Rubi

    Since the beginning of recorded history, mathematicians have been amassing mathematical truths at an ever greater rate and into ever more esoteric realms.  However, this vast amount of knowledge has not been systematically organized so the precise formula required to solve a particular problem can easily be found.  It's like leaves scattered on a lawn, rather than organized into a heavily branched tree with each leaf attached to the appropriate limb. 

## It's Feasible
    I am convinced much of mathematical knowledge can be organized into a rule-based decision tree that is unique and optimal.  Others have proposed similar such grandiose programs, but the rule-based paradigm actually makes it possible to accomplish it.  And this is not just armchair speculation.

    Over my almost 40-year career implementing computer algebra systems, I have been driven to the realization that rule-based systems are the optimal way to get optimal results.  This is not limited to my current focus: indefinite integration.  The ***muMath*** and ***Derive*** systems I co-authored are general purpose programs able to solve a broad range of problems.  Throughout their development these systems gained knowledge by the addition of new rules and the generalization of existing ones.

    David Stoutemyer and I began the design and implementation of ***muMath*** in the late 1970s.  From the earliest versions, despite being limited to a 64 kilobyte address space, the system provided a mechanism for assigning rules to the property lists of functions and operators.  When an expression was being evaluated, the property list of its top-level function or operator was searched to see if there was a rule specifically for the expression's second-level function or operator.  If so, the rule was applied and the process repeated recursively until no more rules applied. 

    Although crude by today's standards, this two-level pattern matching mechanism was used extensively in the implementation of ***muMath***.  Also its modularity and simplicity allowed users to add their own rules to the system.  ***Derive*** was also heavily dependent on rules to simplify, solve and integrate expressions; but the rules were "hard wired" in programming code.  Although more powerful than ***muMath***, ***Derive*** was sometimes criticized for not allowing users to define their own rules for built-in functions and operators. 

    Computer hardware and software are highly ephemeral, so the mathematical knowledge in <b><i>muMath</i></b> and <b><i>Derive</i></b> will soon be lost. 
      After development of <b><i>Derive</i></b> was terminated prematurely in 2005, I was determined to find a way to pass on the accumulated knowledge in such systems that would survive changing technology. 
    </p>
    <p>
      To that end, I began implementing a <b>Ru</b>le-<b>B</b>ased <b>I</b>ntegrator, nicknamed <b><i>Rubi</i></b>. 
      Currently it consists of over 6000 integration rules organized into a decision tree that uniquely determines the appropriate rule to apply to a given integrand. 
      Stored as a simple directed graph, this decision tree is what distinguishes <b><i>Rubi</i></b> from the program code used by its predecessors to select rules. 
    </p>
    <p>
      Indefinite integration accounts for only a tiny fraction of all mathematical knowledge. 
      However, based on my experience implementing <b><i>muMath</i></b> and <b><i>Derive</i></b>, I see no reason why much of the rest of mathematics cannot be organized as a rule-based decision tree as well. 
      Certainly much of analysis including equation solving, expression simplification, differentiation, summation, limits, etc. can be automated using this paradigm. 
    </p>
    <h4>It's Desirable</h4>
    <p>
      So assuming a discipline of mathematics can be reduced to a rule-based decision tree, is it worth the considerable effort required? 
      My experience implementing <b><i>Rubi</i></b> clearly indicates the answer is a resounding <i>yes!</i> 
      The benefits include: 
    </p>
    <ul>
      <li>
        <p>
          While loading a rule-based system, it is easy to enclose each rule in a "wrapper" that displays the rule when it is applied and temporarily suspends evaluation so the result of the application is displayed. 
          This is exactly what occurs in <b><i>Derive 6.1</i></b>, and now <b><i>Rubi</i></b>, when showing the steps required to simplify an expression. 
          Not only is this ability to show steps great for pedagogical purposes, when debugging the system it makes it relatively easy to track down errant rules. 
        </p>
      </li>
      <li>
        <p>
          The ability to craft rules tailored for specific classes of problems makes possible the fine control required to produce optimal results. 
          Whereas systems that depend on monolithic, one-size-fits-all algorithms frequently return dramatically inferior ones. 
          For example, there are hundreds of problems in the integration test suite where the major commercial systems return incomprehensible, 
            multi-page antiderivatives, but <b><i>Rubi</i></b> returns a simple, compact one involving only elementary functions.
      </li>
      <li>
        <p>
          A rule-based system solves problems by evaluating predicate tests in a decision tree to determine the appropriate rule to apply. 
          For a balanced tree having <i>n</i> rules, log<sub>2</sub> <i>n</i> test evaluations are required to select the appropriate rule. 
          For example, since <b><i>Rubi 4.8</i></b> has 6,178 rules in a relatively balanced tree, it only needs to evaluate 12.6 tests on average to select an integration rule.
        </p>
        <p>
          To fully solve a problem several such applications may be required. 
          For example, <b><i>Rubi</i></b> uses 308,301 rule applications to integrate the 55,430 problems in its test suite, for an average of 5.56 applications per problem. 
        </p>
        <p>
          Therefore, only about 70 (12.6 x 5.56) tests are required to fully integrate a typical problem in the test suite. 
          What's more, the tests are fast and easy to perform. 
          For example, common in <b><i>Rubi</i></b> are tests to determine if an exponent is an integer, fraction or symbolic; 
            or if the discriminant of a quadratic (<i>b</i><sup>2</sup>-4<i>ac</i>) is positive, negative or of unknown sign. 
        </p>
        <p>
          But since <b><i>Rubi 4.8</i></b> is slowed down by its use of pattern matching to search down a list of over 6,000 rules, it is only able to integrate expressions at 
            roughly the same rate as <b><i>Mathematica</i></b>'s built-in integrator. 
          However, the forthcoming version 5 of <b><i>Rubi</i></b> uses the highly efficient <i>if-then-else</i> control construct instead of pattern matching to select rules. 
          Preliminary testing indicates <b><i>Rubi 5</i></b> integrates expressions almost 2 orders of magnitude <i>faster</i> than <b><i>Rubi 4.8</i></b> or <b><i>Mathematica</i></b>. 
        </p>
      </li>
      <li>
        <p>
          Since virtually all computer algebra systems provide an <i>if-then-else</i> control construct, it will be relatively easy to port <b><i>Rubi 5</i></b> to a variety of such systems.
          Already written are programs that automatically translate <i>if-then-else</i> decision trees written in <b><i>Mathematica</i></b> into the syntax used by 3 other computer algebra systems.
        </p>
      </li>
      <li>
        <p>
          In a rule-based system each rule is independent in the sense that it can be added to, or deleted from, the system without affecting the other rules. 
          This modularity makes implementing such systems amenable to group development with individuals able to focus on their own areas of expertise. 
        </p>
      </li>
      <li>
        <p>
          The decision tree of a rule-based system must provide an appropriate rule for <i>every</i> possible instance of a given form. 
          During development, "holes" in the tree indicate exactly where new rules can and need to be discovered. 
          Time and again during the development of <b><i>Rubi</i></b>, filling such holes has resulted in finding hitherto unknown (at least to me) integration formulas. 
          Thus the process of implementing a rule-based system often leads to the discovery of some exciting new mathematics. 
        </p>
      </li>
    </ul>
    <p>
      All the integration rules, test suite problems and results demonstrating the above benefits are freely available on <a href="http://www.apmaths.uwo.ca/~arich/">Rubi's website</a>.
    </p>
    <h4>It's Real</h4>
    <p>
      Finally it should be noted that <b><i>Rubi</i></b> is an ever improving, but imperfect, model of the actual integration decision tree existing in some Platonic sense. 
      In the same way, software simulating a hurricane is just an imperfect model of the actual hurricane blowing in the physical world. 
      So <b><i>Rubi</i></b> may be just a model, but she's a darn good-looking one.
    </p>
    <p>
      Not only does an optimal integration decision tree exist, it is unique. 
      Time and again, in order to achieve optimal antiderivatives for integrands of a given form, I was forced to restructure <b><i>Rubi</i></b>'s decision tree and/or discover new rules. 
      Often this repetitive process severely tested my deeply held belief that an optimal set of rules for integrating expressions must exist. 
      But eventually the process always did converge, leaving me no choice in the design of the decision tree.
    </p>
    <p>
      <b><i>Rubi</i></b> provides proof-of-concept of the utility of organizing mathematical knowledge in the form of a rule-based decision tree. 
      Hopefully it will convince others in the math and computer science communities to join the rule-based revolution, and explore whether it is
        applicable to their field of interest as well.
    </p>
    <p style="color: #C12020">
      The above is a preprint of an article to appear in the 25th anniversary issue of the <i>Derive Newsletter</i> 
      published by the <a href=http://www.austromath.at/dug/>Derive & CAS-TI User Group</a>.
    </p>
    <p align=center>
      <A style="color: green" href="index.html"><b><i>Rubi</i></b> home</A>
    </p>
  </body>
</html>


