---
banner: "https://i.imgur.com/lnv2DcH.jpeg"
cssclasses:
  - file_centered
  - dataview-list
---
<center><h3>Active Quests</h3></center>

```dataview
LIST WITHOUT ID 
	"<span class=\"dataview-list-title\">" + file.link + "&nbsp;-&nbsp;" + "[[" + dest + "]]" + "</span>"
FROM "Quests"
WHERE contains(tags, "quest_active")
SORT file.ctime ASC
```

---

<center><h3>Dice Roll History</h3></center>

```dataviewjs
const sessionNotes = dv.pages('"Session Notes"')
	.sort(page => page.file.cday, "asc");

var ones = [],
	twenties = [],
	labels = sessionNotes.map(p => p.file.name).values;

sessionNotes.forEach(session => {
	var totalOnes = 0;
	var totalTwenties = 0;

	// Sum the natural ones
	if (session.file.frontmatter.ian1 !== undefined) {
		totalOnes += session.file.frontmatter.ian1;
	}
	if (session.file.frontmatter.john1 !== undefined) {
		totalOnes += session.file.frontmatter.john1;
	}
	if (session.file.frontmatter.mike1 !== undefined) {
		totalOnes += session.file.frontmatter.mike1;
	}
	if (session.file.frontmatter.peter1 !== undefined) {
		totalOnes += session.file.frontmatter.peter1;
	}
	// Sum the natural twenties
	if (session.file.frontmatter.ian20 !== undefined) {
		totalTwenties += session.file.frontmatter.ian20;
	}
	if (session.file.frontmatter.john20 !== undefined) {
		totalTwenties += session.file.frontmatter.john20;
	}
	if (session.file.frontmatter.mike20 !== undefined) {
		totalTwenties += session.file.frontmatter.mike20;
	}
	if (session.file.frontmatter.peter20 !== undefined) {
		totalTwenties += session.file.frontmatter.peter20;
	}
	ones.push(totalOnes);
	twenties.push(totalTwenties);
})

const chartData = {
	type: 'line',
	data: {
		labels: labels,
		datasets: [
			{label: "Natural 1's", data: ones, backgroundColor: ['#FF8989'], borderColor: ['#FF8989']}, 
			{label: "Natural 20's", data: twenties, backgroundColor: ['#7ABD91'], borderColor: ['#7ABD91']},
		],
	}
};

window.renderChart(chartData, this.container);
```

---

<center><h3>Dice Roll Totals</h3></center>

```dataviewjs
const labels = ["Ian", "John", "Mike", "Peter"];

const nat1s = [
	DataviewAPI.pages('"Session Notes"').filter(item => item.hasOwnProperty('ian1')).values.reduce((sum, item) => sum + item.ian1, 0),
	DataviewAPI.pages('"Session Notes"').filter(item => item.hasOwnProperty('john1')).values.reduce((sum, item) => sum + item.john1, 0),
	DataviewAPI.pages('"Session Notes"').filter(item => item.hasOwnProperty('mike1')).values.reduce((sum, item) => sum + item.mike1, 0),
	DataviewAPI.pages('"Session Notes"').filter(item => item.hasOwnProperty('peter1')).values.reduce((sum, item) => sum + item.peter1, 0),
];

const nat20s = [
	DataviewAPI.pages('"Session Notes"').filter(item => item.hasOwnProperty('ian20')).values.reduce((sum, item) => sum + item.ian20, 0),
	DataviewAPI.pages('"Session Notes"').filter(item => item.hasOwnProperty('john20')).values.reduce((sum, item) => sum + item.john20, 0),
	DataviewAPI.pages('"Session Notes"').filter(item => item.hasOwnProperty('mike20')).values.reduce((sum, item) => sum + item.mike20, 0),
	DataviewAPI.pages('"Session Notes"').filter(item => item.hasOwnProperty('peter20')).values.reduce((sum, item) => sum + item.peter20, 0),
];

const chartData = {
	type: 'bar',
	data: {
		labels: labels,
		datasets: [
			{label: "Natural 1's", data: nat1s, backgroundColor: ['#FF8989']},
			{label: "Natural 20's", data: nat20s, backgroundColor: ['#7ABD91']},
		]
	}
}

window.renderChart(chartData, this.container)
```