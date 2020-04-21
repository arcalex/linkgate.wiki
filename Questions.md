This section will include the questions that came up in the interviews with researchers, and the name of the interviewee. 

**Ed Summers**
Q1: What type of link is being extracted and saved? An anchor tag, images, style sheets, etc…. are those in scope? (He recognises most people are interested in anchor tags, but like where images / stylesheets / etc are hosted in content delivery networks in different domains, knowing where those are is interesting when you’re trying to understand a web archive)

Q2: He was at one of the web archive datathon events organised by Ian Milligan, and they were generating visualisations using Gephi, and what they realised was that what they initially thought was a visualisation of the web archive was actually a visualisation of the web archive AND links to things outside of the web archive. They saw that there were lots of links to social media; there were domains that were linking to twitter, FB, … but looking at the visualisation, it gave the impression that all the content was in the archive. But it wasn’t.
He doesn’t know how you’d store that or make that available, but he was thinking that as you’re reading the WAT data and putting it into the link-serv, maybe there could be some kind of notation for knowing whether the resource that’s the target of the link has been archived or not.

**Ian Milligan**
Q1: Is the tool cloud-based? 

**Ryan Deschamps**
Q1: Would LinkGate take care of the preprocessing?

**Emily Maemura**
Q1: Could LinkGate visualise metadata in WARCs?

**Erin Gallagher**
Q1: Can LinkGate be used for social network analysis?

**Mitchell Whitelaw**
Q1: Is LinkGate customizable?

**Grant**
Q1: Does LG support .gefx file format?
Q2: One other bit of info that may help you is to know that I used the Python module known as networkX to handle processing the raw scraped profile data into a graph format for Gephi. It seems to be one of the standard tool for Python users who deal with network graphs, so I presume the easier it is to use LinkGate in a pipeline that involves networkx, the better.
****