# Welcome to the FindPlayersWithZero-or-OneLosses-LeetCode wiki!

<h2>Problem Statement</h2>

<h3>Description</h2>
<p>You are given a list of matches, where each match is represented as a pair <code>[winner, loser]</code>. The task is to find players who have not lost any matches and players who have lost exactly one match.</p>

<h3>Example</h3>

<p><strong>Input:</strong></p>
<pre><code>matches = [[1,3],[2,3],[3,6],[5,6],[5,7],[4,5],[4,8],[4,9],[10,4],[10,9]]
</code></pre>

<p><strong>Output:</strong></p>
<pre><code>Not lost: [1, 2, 10]<br>Lost once: [4, 5, 7, 8]
</code></pre>

<h3>Constraints</h3>

<ul>
<li>The length of the <code>matches</code> list is between 1 and 10<sup>5</sup>.</li>
<li>Each match is represented by a pair <code>[winner, loser]</code>.</li>
<li>1 &lt;= winner, loser &lt;= 10<sup>5</sup>.</li>
<li>No two matches will have the same outcome.</li>
</ul>

<h3>Possible Solutions</h3>

<p>One possible solution to this problem is to iterate through the list of matches, keeping track of the number of matches each player has lost using a dictionary. After counting the losses, we can iterate through the dictionary to identify players who have not lost any matches and players who have lost exactly one match. We can then sort and return these lists.</p>

<h3>Output</h3>

![image](https://github.com/BilalSubhani/FindPlayersWithZero-or-OneLosses-LeetCode/assets/139504369/9d3db301-f819-4d62-88f5-6f91579632e0)

<h3>Run Time</h3>

![image](https://github.com/BilalSubhani/FindPlayersWithZero-or-OneLosses-LeetCode/assets/139504369/b63e6273-da1d-4f2b-a5e1-6a5a7e0d9b29)

</body>
