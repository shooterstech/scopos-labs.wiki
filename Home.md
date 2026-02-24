# Welcome to the Scopos Labs wiki!

## Description of C# using BabelFish examples:

* [Command Line Examples](https://github.com/shooterstech/scopos-labs/tree/master/csharp/Command%20Line%20Examples): Provides examples of using BabelFish (Scopos' NuGet package for its REST API). 
  * [Match API](https://github.com/shooterstech/scopos-labs/blob/master/csharp/Command%20Line%20Examples/Match%20API%20Example/Program.cs): Looks up information about a match, retrieves a list of the primary Result Lists, and displays the top three participants for each.  
  * [Match Search Example](https://github.com/shooterstech/scopos-labs/blob/master/csharp/Command%20Line%20Examples/Match%20Search%20API%20Example/Program.cs): Uses the MatchSearch request to look up matches a club has hosted. Displays information about the match, including making a call to GetSquaddingList to show the number of participants.
  * [Score History API](https://github.com/shooterstech/scopos-labs/blob/master/csharp/Command%20Line%20Examples/Score%20History%20Example/Program.cs): Looks up all of the public matches an athlete shot in and displays their scores.
  * [Definitions API](https://github.com/shooterstech/scopos-labs/blob/master/csharp/Command%20Line%20Examples/Definition%20API%20Example/Program.cs): Looks up a COURSE OF FIRE, lists the Stage level events, and then lists the range commands.
  * [Shot Input](https://github.com/shooterstech/scopos-labs/blob/master/csharp/Command%20Line%20Examples/Shot%20Input%20Example/Program.cs): Submits a series of simulated shots (and scores) to an Orion match.

* [Orion Results to Excel](https://github.com/shooterstech/scopos-labs/tree/master/csharp/MatchResultsToExcel): This C-Sharp project reads in Result List data, from the Scopos REST API and generates an Excel file.

## Description of python examples:
* [Hello Coffee](https://github.com/shooterstech/scopos-labs/tree/master/python/hello-coffee): Our take on a 'Hello World' project, that returns the number of cups of coffee Scopos engineers have consumed since they started working on Athena.

* [Interpret Course of Fire](https://github.com/shooterstech/scopos-labs/tree/master/python/interpret-course-of-fire-definition): This script demonstrates how to read and interpret a Course of Fire definition. It outputs, to the command line, human readable values learned from the Course of Fire definition. This includes the --range-script command line option that interprets the Course of Fire's Range Script, printing out the Commands and Segments within in, and within that the commands, notes, lights, range timer, stage labels and shot attributes.

* [Graph Shots Over Match](https://github.com/shooterstech/scopos-labs/tree/master/python/graph-shots-over-match): This python script graphs the shot scores of an athlete from a single match over time. If the time taken between two shots is greater than one minute, the interval is highlighted in red. The shot data from the match is retrieved using the Scopos public [GetResultCourseOfFire](https://app.swaggerhub.com/apis/Shooters-Technology/api/1.6.2#/Orion%20Match/GetResultCourseOfFire) API. The following figure is an example output:
![](https://github.com/shooterstech/scopos-labs/blob/master/python/graph-shots-over-match/ExampleFigure.png)


