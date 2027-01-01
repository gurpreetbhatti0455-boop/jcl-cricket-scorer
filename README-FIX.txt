CRICKET SCORER BY JCL — ROOT CAUSE REPAIR

This repair is based on the supplied 658(1).zip.

Two concrete faults fixed:
1) The printable scorecard template contained a literal </script> inside the main page script. Browsers treat that as the end of the real script even when it is inside a JavaScript template string. That exposed the remaining JavaScript as visible text and stopped later app functions (including New Match) from loading. The embedded closing tag is now escaped as <\/script> so the main page script remains intact.
2) The active delegated scoring handler searched only for ".runs button[data-run]". It now catches any "button[data-run]" so Four/Six buttons continue to be handled even if the scoring panel wrapper changes after render.

No scoring button colors, dimensions, or overlay designs were changed.
Replace index.html in the GitHub repository root. The two overlay files are included unchanged.
Validation: page script boundaries and JavaScript syntax checked; ZIP integrity checked. Live Firebase/PRISM verification is still required.
