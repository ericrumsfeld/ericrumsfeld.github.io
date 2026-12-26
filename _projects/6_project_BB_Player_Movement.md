---
layout: page
title: NBA Draft Player Movement Tracker
description: Interactive visualization of NBA Draft prospect rankings across multiple seasons.
img: assets/img/Player_Mvmt_Track_Thumbnail.png
importance: 1
category: Interactive
---


<script src="https://cdn.plot.ly/plotly-3.3.0.min.js"></script>

<div style="display:flex; gap:20px; flex-wrap:wrap; margin-bottom:20px;">
  <div>
    <label for="player">Player</label>
    <select id="player" style="width:230px;"></select>
  </div>
  <div>
    <label for="season">Season</label>
    <select id="season" style="width:150px;"></select>
  </div>
  <div>
    <label for="source">Highlight Article</label>
    <select id="source" style="width:180px;"></select>
  </div>
</div>

<style>
  #movement-plot { width: 100%; min-height: 590px; }

  /* Centers the plot even when it is wider than the content column */
  #movement-plot-wrap { display: flex; justify-content: center; }

  /* Larger screens: 125% of the content column, never wider than the screen.
     Avoid var() inside calc() here: the site's CSS minifier breaks it. */
  @media (min-width: 768px) {
    #movement-plot {
      flex-shrink: 0;
      width: max(100%, min(125%, 100vw - 60px));
      min-height: 688px;
    }
  }
</style>

<div id="movement-plot-wrap"><div id="movement-plot"></div></div>

<script>
(async function () {
  const [response, draftResponse] = await Promise.all([
    fetch("{{ '/assets/json/boards.json' | relative_url }}"),
    fetch("{{ '/assets/json/drafts.json' | relative_url }}").catch(() => null)
  ]);

  if (!response.ok) {
    document.getElementById('movement-plot').textContent =
      'Could not load ranking data.';
    return;
  }

  const boards = await response.json();

  // Draft results. If they can't be loaded, the page still works without them.
  const drafts = draftResponse && draftResponse.ok
    ? await draftResponse.json().catch(() => []) : [];

  // Match names ignoring accents, e.g. "Nolan Traoré" = "Nolan Traore"
  const nameKey = name =>
    name.normalize('NFD').replace(/[\u0300-\u036f]/g, '').toLowerCase().trim();

  const escapeHtml = text =>
    text.replaceAll('&', '&amp;').replaceAll('<', '&lt;');

  const playerSelect = document.getElementById('player');
  const seasonSelect = document.getElementById('season');
  const sourceSelect = document.getElementById('source');

  const seasons = [...new Set(boards.map(d => d.season))].sort();

  seasons.forEach(season => {
    seasonSelect.add(new Option(season, season));
  });

  // Default to the most recent season (e.g. 2026-27)
  seasonSelect.value = seasons[seasons.length - 1];

  // Top-ranked player on the most recent board date of a season
  function topPlayer(seasonData) {
    const latestDate = seasonData.reduce(
      (max, d) => d.boardDate > max ? d.boardDate : max, '');
    const latest = seasonData.filter(d => d.boardDate === latestDate);
    latest.sort((a, b) => a.rank - b.rank);
    return latest.length ? latest[0].fullName : undefined;
  }

  // List the article sources available in the selected season.
  // Keeps the current choice if that season has it, otherwise "None".
  function updateSources() {
    const sources = [...new Set(
      boards.filter(d => d.season === seasonSelect.value)
            .map(d => d.source)
    )].sort();

    const previous = sourceSelect.value;
    sourceSelect.replaceChildren(new Option('None', ''));

    sources.forEach(source => {
      sourceSelect.add(new Option(source, source));
    });

    sourceSelect.value = sources.includes(previous) ? previous : '';
  }

  function updatePlayers() {
    const seasonData = boards.filter(d => d.season === seasonSelect.value);
    const players = [...new Set(
      seasonData.map(d => d.fullName)
    )].sort();

    const previous = playerSelect.value;
    playerSelect.replaceChildren();

    players.forEach(player => {
      playerSelect.add(new Option(player, player));
    });

    playerSelect.value = players.includes(previous)
      ? previous
      : (topPlayer(seasonData) || players[0]);

    drawPlot();
  }

  // Text, lines and dots are drawn at 125% on larger screens, 100% on phones
  const largeScreen = window.matchMedia('(min-width: 768px)');

  // Wide enough for the event labels and legend to share one row above the plot
  const wideScreen = window.matchMedia('(min-width: 1400px)');

  // Every color on the plot
  const COLORS = {
    player: '#d93d59',      // rose red: selected player
    highlight: '#edae49',   // marigold: highlighted article
    draft: '#003d5b',       // deep navy: draft pick
    march: '#7b4fa3',       // violet: March Madness
    combine: '#00897b',     // sea teal: NBA Combine
    rounds: '#7ba7c7',      // soft steel blue: Lottery / round lines
    others: 'rgba(112,138,160,0.17)', // misty slate: all other players
    title: '#1f2f3d',
    text: '#4a5b6a',
    grid: '#e4ebf1',
    axis: '#9fb0be',
    plotBackground: '#f9fbfc',
    pageBackground: '#ffffff'
  };

  function drawPlot() {
    const scale = largeScreen.matches ? 1.25 : 1;
    const wide = wideScreen.matches;

    const season = seasonSelect.value;
    const player = playerSelect.value;

    const seasonData = boards.filter(d => d.season === season);
    const playerData = seasonData
      .filter(d => d.fullName === player)
      .sort((a, b) => a.boardDate.localeCompare(b.boardDate));

    // Background: each other player's trajectory
    const otherPlayers = [...new Set(
      seasonData.map(d => d.fullName)
    )].filter(name => name !== player);

    const traces = otherPlayers.map(name => {
      const rows = seasonData
        .filter(d => d.fullName === name)
        .sort((a, b) => a.boardDate.localeCompare(b.boardDate));

      return {
        x: rows.map(d => d.boardDate),
        y: rows.map(d => d.rank),
        type: 'scatter',
        mode: 'lines+markers',
        line: {color: COLORS.others, width: 1 * scale},
        marker: {color: COLORS.others, size: 3 * scale},
        hoverinfo: 'skip',
        showlegend: false
      };
    });

    const hovertemplate =
      '<b>' + escapeHtml(player) + '</b><br>' +
      'Source: %{customdata[0]}<br>' +
      'Date: %{x}<br>' +
      'Rank: %{y}<extra></extra>';

    // Foreground: selected player
    traces.push({
      x: playerData.map(d => d.boardDate),
      y: playerData.map(d => d.rank),
      customdata: playerData.map(d => [d.source]),
      type: 'scatter',
      mode: 'lines+markers',
      name: player,
      line: {color: COLORS.player, width: 2.5 * scale},
      marker: {color: COLORS.player, size: 8 * scale, line: {color: COLORS.pageBackground, width: 1 * scale}},
      hovertemplate: hovertemplate
    });

    // Highlighted article: gold dots drawn over the player's red dots
    const highlighted = playerData.filter(d => d.source === sourceSelect.value);

    if (highlighted.length) {
      traces.push({
        x: highlighted.map(d => d.boardDate),
        y: highlighted.map(d => d.rank),
        customdata: highlighted.map(d => [d.source]),
        type: 'scatter',
        mode: 'markers',
        name: sourceSelect.value,
        marker: {color: COLORS.highlight, size: 8 * scale, line: {color: COLORS.pageBackground, width: 1 * scale}},
        hovertemplate: hovertemplate
      });
    }

    // NBA Draft result: dark blue dot in the "Draft" column at the right edge.
    // The column only appears for seasons that have draft results.
    const seasonDraft = drafts.filter(d => d.season === season);
    const hasDraft = seasonDraft.length > 0;
    const draftPick = seasonDraft.find(
      d => nameKey(d.fullName) === nameKey(player));

    if (draftPick) {
      traces.push({
        x: [0],
        y: [draftPick.pick],
        xaxis: 'x2',
        yaxis: 'y',
        type: 'scatter',
        mode: 'markers',
        name: 'Draft Pick: ' + draftPick.pick,
        marker: {color: COLORS.draft, size: 11 * scale, line: {color: COLORS.pageBackground, width: 1 * scale}},
        cliponaxis: false,
        hovertemplate:
          '<b>' + escapeHtml(player) + '</b><br>' +
          draftPick.year + ' NBA Draft<br>' +
          'Pick: ' + draftPick.pick + '<br>' +
          'Team: ' + escapeHtml(draftPick.team) + '<extra></extra>'
      });
    }

    // Right end of the date axis, leaving room for the Draft column
    const datesEnd = !hasDraft ? 1 : (largeScreen.matches ? 0.94 : 0.8);


// Keys must match the "season" values in boards.json (e.g. '2024-25')
const seasonEvents = {
  '2023-24': {
    marchStart: '2024-03-21',
    marchEnd: '2024-04-08',
    combineStart: '2024-05-12',
    combineEnd: '2024-05-19'
  },
  '2024-25': {
    marchStart: '2025-03-20',
    marchEnd: '2025-04-07',
    combineStart: '2025-05-11',
    combineEnd: '2025-05-18'
  },
  '2025-26': {
    marchStart: '2026-03-19',
    marchEnd: '2026-04-06',
    combineStart: '2026-05-10',
    combineEnd: '2026-05-17'
  },
  '2026-27': {
    marchStart: '2027-03-18',
    marchEnd: '2027-04-05'
    // TODO: add combineStart / combineEnd once the 2027 Combine dates are announced
  }
};


const selectedEvents = seasonEvents[season];

// Latest board date this season: event lines after it are hidden,
// so future events don't stretch the x-axis. They appear automatically
// once boards.json has boards dated on or after them.
const lastBoardDate = seasonData.reduce(
  (max, d) => d.boardDate > max ? d.boardDate : max, '');

const eventShapes = (selectedEvents ? [
  // March Madness boundaries
  {
    type: 'line',
    xref: 'x',
    yref: 'paper',
    x0: selectedEvents.marchStart,
    x1: selectedEvents.marchStart,
    y0: 0,
    y1: 1,
    line: {
      color: COLORS.march,
      width: 2 * scale,
      dash: 'dash'
    }
  },
  {
    type: 'line',
    xref: 'x',
    yref: 'paper',
    x0: selectedEvents.marchEnd,
    x1: selectedEvents.marchEnd,
    y0: 0,
    y1: 1,
    line: {
      color: COLORS.march,
      width: 2 * scale,
      dash: 'dash'
    }
  },

  // NBA Combine boundaries
  {
    type: 'line',
    xref: 'x',
    yref: 'paper',
    x0: selectedEvents.combineStart,
    x1: selectedEvents.combineStart,
    y0: 0,
    y1: 1,
    line: {
      color: COLORS.combine,
      width: 2 * scale,
      dash: 'dash'
    }
  },
  {
    type: 'line',
    xref: 'x',
    yref: 'paper',
    x0: selectedEvents.combineEnd,
    x1: selectedEvents.combineEnd,
    y0: 0,
    y1: 1,
    line: {
      color: COLORS.combine,
      width: 2 * scale,
      dash: 'dash'
    }
  }
] : []).filter(shape => shape.x0 && shape.x0 <= lastBoardDate);


    
// Date range from the boards alone, with a little padding. Set explicitly because
// the event names would otherwise stretch the axis on small screens.
const firstBoardDate = seasonData.reduce(
  (min, d) => d.boardDate < min ? d.boardDate : min, lastBoardDate);
const datePadding =
  Math.max((Date.parse(lastBoardDate) - Date.parse(firstBoardDate)) * 0.055, 864e5);
const dateRange = [
  new Date(Date.parse(firstBoardDate) - datePadding).toISOString(),
  new Date(Date.parse(lastBoardDate) + datePadding).toISOString()
];

// Event names above the plot, centered over their pair of dashed lines
const labelRow = 18 * scale;

const eventLabels = (selectedEvents ? [
  { text: 'March Madness', color: COLORS.march, row: 0, nudge: -8,
    start: selectedEvents.marchStart, end: selectedEvents.marchEnd },
  // Raised one row on narrower screens so the two names don't collide
  { text: 'NBA Combine', color: COLORS.combine, row: wide ? 0 : 1, nudge: 8,
    start: selectedEvents.combineStart, end: selectedEvents.combineEnd }
] : []).filter(event => event.start && event.start <= lastBoardDate)
  .map(event => {
    const middle = (Date.parse(event.start) + Date.parse(event.end)) / 2;
    return {
      xref: 'x',
      // If only the first line is showing so far, sit above that line
      x: event.end <= lastBoardDate
        ? new Date(middle).toISOString().slice(0, 10) : event.start,
      xshift: wide ? event.nudge : 0, // small gap when side by side
      yref: 'paper',
      y: 1,
      yanchor: 'bottom',
      yshift: (wide ? 8 : 3) * scale + event.row * labelRow,
      text: '<b>' + event.text + '</b>',
      showarrow: false,
      font: { size: 12 * scale, color: event.color }
    };
  });

// Space above the plot: title, then legend, then event names.
// On wide screens the legend and event names share a row.
const titleTop = wide ? 45 : (largeScreen.matches ? 25 : 12);
const marginTop = wide ? 119 : (largeScreen.matches ? 168 : 160);
const marginBottom = 100 * scale;
const plotHeight =
  (largeScreen.matches ? 688 : 590) - marginTop - marginBottom;
const legendY = 1 + (wide ? 3 : 2 * labelRow + 6) / plotHeight;

const layout = {
  // Dynamic plot title
  title: {
    text: `${player} Rank Movement ${season.replace('-', '–').replace(/20(\d{2})$/, '$1')}`,
    x: 0.5,
    xanchor: 'center',
    font: {
      size: 20 * scale,
      color: COLORS.title
    },
    yref: 'container',
    y: 1,
    yanchor: 'top',
    pad: { t: titleTop }
  },

  // X-axis
  xaxis: {
    title: {
      text: 'Article Date',
      font: { size: 15 * scale, color: COLORS.text },
      standoff: 15 * scale
    },
    type: 'date',
    range: dateRange,
    domain: [0, datesEnd],
    gridcolor: COLORS.grid,
    tickfont: { size: 12 * scale, color: COLORS.text },
    automargin: true
  },

  // Draft column
  ...(hasDraft && {
    xaxis2: {
      domain: [datesEnd, 1],
      anchor: 'y',
      range: [-1, 1],
      fixedrange: true,
      showgrid: false,
      zeroline: false,
      showticklabels: wide, // would overlap the dates on narrower screens
      tickvals: [0],
      ticktext: ['Draft'],
      tickangle: 0,
      tickfont: { size: 12 * scale, color: COLORS.draft }
    }
  }),

  // Y-axis
  yaxis: {
    title: {
      text: 'Big Board Rank',
      font: { size: 15 * scale, color: COLORS.text },
      standoff: 15 * scale
    },
    range: [105, 0],
    gridcolor: COLORS.grid,
    zerolinecolor: COLORS.axis,
    tickfont: { size: 12 * scale, color: COLORS.text },
    automargin: true
  },

  // Blue horizontal reference lines + March Madness / Combine event lines
  shapes: [14, 30, 60].map(rank => ({
    type: 'line',
    xref: 'paper',
    x0: 0,
    x1: 1,
    yref: 'y',
    y0: rank,
    y1: rank,
    line: {
      color: COLORS.rounds,
      dash: 'dash',
      width: 1.5 * scale
    }
  })).concat(eventShapes),

  // Upward arrows that start at the right end of each dashed line
  annotations: [
    { rank: 14, label: 'Lottery' },
    { rank: 30, label: '1st Round' },
    { rank: 60, label: '2nd Round' }
  ].map(item => ({
    xref: 'paper',
    x: 1,
    yref: 'y',
    y: item.rank,

    // Shift up by the arrow's length so its tail (not its head) sits on the line
    ax: 0,
    ay: 20 * scale,
    yshift: 20 * scale,

    text: item.label,
    showarrow: true,

    arrowhead: 2,
    arrowsize: 1,
    arrowwidth: 1.5 * scale,
    arrowcolor: COLORS.rounds,

    font: {
      size: 11 * scale,
      color: COLORS.text
    },

    xanchor: 'left',
    align: 'left',
    bgcolor: 'rgba(255,255,255,0.85)',
    borderpad: 2
  })).concat(eventLabels),

  // Give labels and arrows enough space
  margin: {
    l: 100 * scale,
    r: 100 * scale,
    t: marginTop,
    b: marginBottom
  },

  hovermode: 'closest',
  hoverlabel: { font: { size: 13 * scale } },

  // Legend above the plot, aligned to its left edge
  showlegend: true,
  legend: {
    orientation: 'h',
    x: 0,
    xanchor: 'left',
    y: legendY,
    yanchor: 'bottom',
    font: { size: 12 * scale, color: COLORS.text }
  },
  paper_bgcolor: COLORS.pageBackground,
  plot_bgcolor: COLORS.plotBackground
};


    Plotly.react('movement-plot', traces, layout, {
  responsive: true,
  displaylogo: false,
  modeBarButtonsToRemove: ['select2d', 'lasso2d']
});
  }

  seasonSelect.addEventListener('change', () => {
    updateSources();
    updatePlayers();
  });
  playerSelect.addEventListener('change', drawPlot);
  sourceSelect.addEventListener('change', drawPlot);
  largeScreen.addEventListener('change', drawPlot);
  wideScreen.addEventListener('change', drawPlot);

  updateSources();
  updatePlayers();
})();
</script>


