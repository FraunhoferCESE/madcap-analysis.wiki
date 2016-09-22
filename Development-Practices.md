# Additional tools
* [FindBugs Eclipse plugin](http://findbugs.sourceforge.net/manual/eclipse.html). To install: Help -> Eclipse Marketplace -> search for FindBugs.

# Definition of "done" 
An issue can be moved to "done" status when:
* For Java code:
   * The code compiles with no errors or warnings
   * All unit tests pass
   * Unit test coverage for new and changed classes is 100%
   * All FindBugs warnings are addressed (i.e., fixed or ignored with approval)   
   * All changed code has complete Javadoc
* For web code (HTML, CSS, JavaScript):
   * All JavaScript functions have a comment that describes their purpose and what the method parameters are (if any)
   * Formatted so that line wraps occur at 120 characters. If using Eclipse WTP, this is set using:
      - Window -> Preferences
      - Web -> HTML Files -> Editor -> Change Line Width to 120
      - JavaScript -> Code Style -> Formatter -> New... (Give the profile a name) -> Edit -> Line Wrapping -> Change Maximum Line Width to 120
* Relevant documentation has been updated (e.g., Wiki documentation)
* Relevant issue numbers are referenced in the Git commit message
* The code has been merged into 'master' and pushed