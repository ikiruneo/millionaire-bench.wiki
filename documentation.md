## Quick Start

`Benchmark.py` should work with local LLM servers like LM Studio as well as any other OpenAI API compatible URL like openrouter.ai/api.

1. Edit the benchmark.py: change `SERVER_URL`, add `API_KEY` (if needed), set `MODEL_NAME` and sampling parameters.
  
2. Run the benchmark script:
  
  ```
  python3 benchmark.py
  ```
  
3. You can view the Leaderboard locally by running this in your `millionaire-bench` folder:
  

```
python3 -m http.server 8020
```

visit http://127.0.0.1:8020/ from your browser.

## Additional features

After starting the benchmark.py you are greeted with:

```
Wer wird Millionär? Benchmark
=====================================
Model:    qwen/qwen3-1.7b
URL:      http://localhost:1234
Sampling: T:0.8, P:0.95, K:40
-------------------------------------
Show full LLM response? [y/N]
```

Here you can make sure everything is set up correctly before running it. If it is not set up correctly, you can change the settings by editing the `benchmark.py` file directly (lines 12-17).

### 1. Show full LLM response

You have the option to choose between different output structures.

#### Minimal (default)

```
Show full LLM response? [y/N] n
Game 01/45:
Game 02/45: [...4]
Game 03/45: [......7]
```

In Game 02/45 we can see that the LLM got 3 questions right and failed the 4th question.

#### Verbose

```
Show full LLM response? [y/N] y
Game 01/45:
└─ Failed at Level 1
   ├─ Q: Ein bekanntes Sprichwort heisst: 'Alter... ?'
   ├─ LLM Answer: 'D'
   ├─ Correct is: 'B'
   └─ Full Response: '<think>
Okay, let's see. The question is about the German proverb "Alter... ?" and we have to choose between A: Norwege, B: Schwede, C: Daene, D: Englaender.

First, I remember that proverbs often have a specific answer. The phrase "Alter..." is a common one, and I think the answer is related to a country. The options are Norwegian, Swedish, Danish, and English.

Wait, the phrase "Alter...?" is a well-known one in German, and the answer is usually "Engländer" (Englishman). But I need to be sure. Let me think. In German, the proverb "Alter...?" is often followed by "Engländer" because it's a common saying. The other options are Norwegian, Swedish, and Danish, which are all countries, but the standard answer is English. So the correct answer should be D: Englaender.
</think>

D'
```

In this example a thinking model was used, so the `Full Response` can get pretty lengthy. This output is only generated for incorrect answers. The main purpose of this is to check if the answer given by the LLM is phrased correctly as the `LLM Answer` - which in this case, it is.

### 2. Saving results

After 45/45 games are played, the program will ask to save the model's `result.json` depending on your `SERVER_URL` either in `results/local` or `results/cloud`. This behavior can be overwritten:

```
[...]
Game 45/45: [..3]

Server URL suggests saving in results/local/
Save result in results/local? (Y/n): n
Do not save=1, Save in results/cloud=2 (1/2): 1
Results will not be saved to file.
Results not saved.
```

### 3. Update Leaderboard

After saving the results file (or not) the program will ask you to update the leaderboard. This consists of two steps:

1. updating the `color_mapping.json`
2. updating both `leaderboard_cloud.json` & `leaderboard_local.json`

This can also be triggered manually by running this in the `leaderboard` folder:

```
python3 update.py
```

#### Update color_mapping.json

The models are assigned one of two categories:

1. For local models: Reasoning / Non-Reasoning
2. For cloud models: Open Weight / Closed Weight

The program goes through all models that have not been assigned a color category like this:

```
Want to update the Leaderboard? [Y/n]

gpt-oss-20b has not been assigned. Where should I assign it?
1. local_instruct
2. local_thinking
Enter choice (1/2): 2
Assigned to local_thinking
```

and removes models that no longer have a result.json

```
qwen3-1.7b is assigned to local_instruct but has no result file. It was **removed** from the color_mapping.

Updated color_mapping.json saved.
```

The `index.html` file will grab the color mapping and apply it to the leaderboard table on the website.

#### Update leaderboard.json

This happens automatically after updating the color mapping.

```
Leaderboard updated successfully!
```