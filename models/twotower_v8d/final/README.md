---
tags:
- sentence-transformers
- sentence-similarity
- feature-extraction
- generated_from_trainer
- dataset_size:46364
- loss:MultipleNegativesRankingLoss
base_model: intfloat/multilingual-e5-base
widget:
- source_sentence: 'query: [PROFILE] 10s · BR · male · American · English

    [GOAL] find the album ''Cry Baby'' by Melanie Martinez, remembered by its distinctive,
    somewhat unsettling, fairytale-like cover art featuring a crying girl and blue
    balloons.  (LH)

    [T1] USER: I''m looking for an album I saw once, it had a really unique and artistic
    cover. | REC: Cry Baby – Melanie Martinez | REACTION: liked

    [T4] USER: Pacify Her" is a great one too! But seriously, can we please play ''Pity
    Party'' now? I really want to hear that song! | REC: Soap – Melanie Martinez |
    ASST: Totally! Since you''re still on a Melanie Martinez kick, how about "Soap"?
    It''s another really cool one from the ''Cry Baby'' album that I think you''ll
    enjoy. | REACTION: liked

    [T5] USER: Okay, "Soap" is cool too! I guess I''ll just listen to whatever you
    recommend from "Cry Baby." Can you play another popular one from the album? |
    REC: Tag, you''re it – Melanie Martinez | ASST: Awesome, I''m glad you''re enjoying
    the picks! Let''s keep the Melanie Martinez vibes going with "Tag, you''re it."
    It''s another great one from her! | REACTION: liked

    [T6] USER: Oh, "Tag, you''re it" is awesome! I love this album so much. What''s
    another good song from Melanie Martinez on ''Cry Baby'' that you recommend? |
    REC: Alphabet Boy – Melanie Martinez | ASST: Awesome! You''re clearly loving Melanie
    Martinez, so let''s try "Alphabet Boy" next. It''s another cool track from her
    "Cry Baby" album! | REACTION: liked

    [NOW] USER: Alphabet Boy" is super good too! I love all her songs. What''s another
    one you recommend from Melanie Martinez? Maybe something that''s not from the
    ''Cry Baby'' album this time?'
  sentences:
  - 'passage: Cake by Melanie Martinez | Album: Cry Baby (Deluxe Edition) | Tags:
    pop Alternative Rock play it loud love at first listen female vocalists cry baby
    Alternative a perfect ending to a perfect album love it | 2015'
  - 'passage: Teddy Bear by Melanie Martinez | Album: Cry Baby (Deluxe Edition) |
    Tags: pop Alternative Rock indie hip hop bonus track dark sweet | 2015'
  - 'passage: Carousel by Melanie Martinez | Album: Dollhouse EP | Tags: 2014 single
    rainy day winter psychedelic pop gothic pop american horror story amazing sundays
    halloween evening american 2015 | 2015'
  - 'passage: Cry For Freedom by White Lion | Album: Big Game | Tags: beautiful hard
    rock amazing songs 1997 myfav test freedom metal 80s favourites all decade80s
    | 1989'
  - 'passage: Pity Party by Melanie Martinez | Album: Pity Party | Tags: rainha ne
    mores my birthday my top 100 of 2015 pity party Dance crybaby single melanie martinez
    gif love at first listen gif amazing lesley gore american | 2015'
  - 'passage: Play Date by Melanie Martinez | Album: Cry Baby (Deluxe Edition) | Tags:
    my top 100 of 2015 best on the album melanie martinez  cute but sad lovely best
    song ever cry baby Alternative pop Alternative Rock melaniejames  electropop |
    2015'
- source_sentence: 'query: [PROFILE] 10s · PH · female · American · English

    [GOAL] find multiple songs from artists who define the pop-punk and alternative
    rock sound of the 2000s, especially those with catchy hooks and emotional lyrics.  (HL)

    [T3] USER: Yes! This is exactly what I was looking for! Jenny is super catchy
    and totally gives me those 2000s pop-punk vibes. Can you recommend more bands
    from that era with similar upbeat and catchy pop-rock songs? | REC: How You Love
    Me Now – Hey Monday | ASST: Totally get it! Since you asked for it, let''s switch
    it up with some Hey Monday! How about "How You Love Me Now"? It''s got that awesome
    pop-punk energy with great female vocals you might really connect with. | REACTION:
    liked

    [T4] USER: Oh, I totally love Hey Monday! But I was actually hoping for something
    similar with male vocals this time. Do you have any other bands from that time
    with a male singer and that same kind of upbeat, catchy pop-rock sound? | REC:
    Candles – Hey Monday | ASST: Absolutely! Glad you liked that one. Sticking with
    Hey Monday, how about "Candles"? It''s another great track from them that I think
    you''ll really enjoy! | REACTION: rejected

    [T5] USER: Hey Monday is cool, but I''m really trying to find more bands with
    *male* vocalists. Do you have any more 2000s pop-punk or alternative rock bands
    with male singers that are super catchy and have that emotional vibe? | REC: 6
    Months – Hey Monday | ASST: Awesome, I''m so happy you''re loving Hey Monday!
    Let''s keep it going with "6 Months" by them. It''s another great one from their
    album that I think you''ll really like! | REACTION: rejected

    [NOW] USER: Okay, I really like Hey Monday, but I''m looking for bands with *male*
    singers. Like, more bands similar to Simple Plan, Good Charlotte, or Fall Out
    Boy from the 2000s. Can you find something like that?'
  sentences:
  - 'passage: 6 Months by Hey Monday | Album: Hold On Tight | Tags: female singer
    easy cool it is about time this song was written and recorded Alternative thumbs
    up falling in love song suprisingly great save ferris bittersweet love recommended
    to me alternative a song for that special someone | 2008'
  - 'passage: Addicted To Me by The Click Five | Album: Modern Minds and Pastimes
    | Tags: on tour 00s sing along quality catchy american boybands rock love this
    biscate music the click 5 addicted to me boy band Alternative | 2007'
  - 'passage: Murder by Bad Religion | Album: New Maps of Hell Deluxe Version | Tags:
    punk pop punk skatepunk swingggg hardcore punk new maps of hell political 2007
    melodic hardcore american rock punk rock | 2007'
  - 'passage: Hot Mess by Cobra Starship | Album: Hot Mess | Tags: energetic party
    time alternative rock eletropop electrorock gossip girl songs i would rock out
    in my room to alt favorites synthpop attitude epic win | 2009'
  - 'passage: Hero / Heroine by Boys Like Girls | Album: Boys Like Girls | Tags: loved
    new love alternative rock workout best songs ever boys with guitars vocals nostalgia
    hero herione Alternative favorites to download | 2007'
  - 'passage: The Greys by Devin Townsend | Album: Ziltoid the Omniscient | Tags:
    song more meaningful than people beautiful hard rock fucking awesome progressive
    metal alien rock incredible metal realization sad canadian rock | 2007'
- source_sentence: 'query: [PROFILE] 10s · BR · female · American · English

    [GOAL] discover multiple songs based on lyrical content, focusing on themes of
    empowerment, self-love, or overcoming challenges, as well as songs that describe
    complex emotional experiences or deep admiration. The listener is open to exploring
    various lyrical styles from introspective pop to socially conscious rock within
    the provided tracks.  (LL)

    [NOW] USER: Can you suggest some tracks that tell a compelling story or express
    admiration for someone?'
  sentences:
  - 'passage: When the Wild Wind Blows - Live At Estadio Nacional, Santiago by Iron
    Maiden | Album: En Vivo! | Tags: Rock Metal | 2012'
  - 'passage: Repeat Pleasure by How To Dress Well | Album: "What Is This Heart?"
    | Tags: experimental neo-soul ambient pop 2014 single pbrnb music choice: indie
    ethereal soul lo-fi i change my mind fav ambient | 2014'
  - 'passage: Does My Breath Smell? by blink-182 | Album: Cheshire Cat | Tags: punk
    pop punk punk rock 90s blink 182 | 1995'
  - 'passage: My Love Is Like A Star by Demi Lovato | Album: Unbroken | Tags: inspiredbyprince
    my love is like a star soul cry powerful voice vocals who qornz power my dance
    room sunflower fave singer-songwriters amazing vocals | 2011'
  - 'passage: Rainbow by Battles | Album: Mirrored | Tags: experimental music i need
    to check out alternative rock high metacritics score recos prog interesting epic
    headwork curious silver apples moon the word rain | 2007'
  - 'passage: Can I Be Him by James Arthur | Album: Back from the Edge | Tags: pop
    talent show british awesome favorite 2017 single Pop hino bbc radio1 playlist
    2017 the x factor airplane | 2016'
- source_sentence: 'query: [PROFILE] 30s · PL · male · Western Contemporary · English

    [GOAL] find multiple songs from iconic rock artists focusing on specific periods
    or album characteristics.  (HL)

    [T1] USER: Can you show me some classic AC/DC tracks from the early 80s or early
    90s that showcase their signature sound? | REC: Thunderstruck – AC/DC | ASST:
    Awesome, glad you liked "Even Flow"! Sticking with that high-energy rock vibe,
    how about "Thunderstruck" by AC/DC? It''s another absolute classic that I think
    you''ll appreciate. | REACTION: liked

    [T2] USER: Yes, "Thunderstruck" is exactly the kind of classic AC/DC I was looking
    for. Great pick! Now, can you give me some essential tracks from Led Zeppelin''s
    early 70s period, perhaps from ''Led Zeppelin IV'' or ''Houses of the Holy''?
    | REC: Hells Bells – AC/DC | ASST: Awesome! Glad to hear "Thunderstruck" was a
    hit and that you''re enjoying that classic hard rock vibe. You absolutely have
    to check out "Hells Bells" by AC/DC then – it''s another absolute banger from
    them! | REACTION: rejected

    [NOW] USER: Hells Bells" is a definite classic, but I was actually looking for
    something from Led Zeppelin, as I mentioned. Can you please focus on essential
    tracks from Led Zeppelin''s early 70s period, perhaps from ''Led Zeppelin IV''
    or ''Houses of the Holy'' to showcase their sound?'
  sentences:
  - 'passage: Hells Bells by AC/DC | Album: The Complete Collection | Tags: hard rock
    live heavy hard Pop bells metal 80s ac/dc awesome rock classic rock | 1980'
  - 'passage: The Divine Zero by Pierce The Veil | Album: The Divine Zero | Tags:
    fucking awesome do not touch me Alternative post-hardcore Rock im crying | 2016'
  - 'passage: If Music Could Talk by The Clash | Album: Sandinista! | Tags: punk mellow
    rock sja fucking awesome political Pop dreadrock 80s british ska rock classic
    rock | 1980'
  - 'passage: Memo by Young Thug | Album: Slime Season 3 | Tags: young thug trap fire
    Hip-Hop/Rap | 2016'
  - 'passage: Let''s Make It by AC/DC | Album: The Razors Edge | Tags: hard rock a
    mover la cabeza cooking whisky swamp and cigar smoke metal essentials 6 of 10
    stars rock classic rock best guitar solos hardandheavy blues rock | 1990'
  - 'passage: Whole Lotta Love by Led Zeppelin | Album: Led Zeppelin II | Tags: blues
    hard rock blues rock rock classic rock british blues psychedelic rock progressive
    rock metal Rock proto-metal | 1969'
- source_sentence: 'query: [PROFILE] 10s · NO · male · Soundtracks · English

    [GOAL] find multiple songs that are popular within specific film or TV show fandoms.  (HL)

    [T2] USER: Yes, "Battle on the Beach" definitely has that intense, dramatic sound
    from Vikings. It feels like one that would resonate with viewers. How about more
    of the emotionally powerful or dramatic battle-themed tracks from the Vikings
    score that resonate with viewers? | REC: Mano e Mano – Trevor Morris | REACTION:
    liked

    [T4] USER: Vikings Attack Village" is definitely another powerful track from Trevor
    Morris, keeping that intense feeling going! But I was actually wondering if you
    could suggest some more highly praised instrumental tracks from the Harry Potter
    and The Sorcerer''s Stone album that capture a sense of wonder or magic, like
    I asked before? | REC: The Sunstone – Trevor Morris | ASST: Awesome! If you''re
    still in the mood for that high-energy, battle-ready sound from Trevor Morris,
    you should check out "The Sunstone." It keeps that intense vibe going strong!
    | REACTION: rejected

    [T5] USER: The Sunstone" is another strong one from Trevor Morris, and I do like
    his work. But I''m still really keen on hearing those iconic and fan-favorite
    tracks from the Harry Potter and The Sorcerer''s Stone soundtrack. Can we try
    for some of those magical, wonder-filled tracks now? | REC: The Eye of Odin –
    Trevor Morris | ASST: Nice! So glad you''re loving these! For another powerful
    and dramatic piece by Trevor Morris from "The Vikings," you might really enjoy
    "The Eye of Odin." It keeps that intense, sweeping feeling going. | REACTION:
    rejected

    [NOW] USER: The Eye of Odin" is another good one for that intense Vikings feel,
    but I really want to switch to Harry Potter now. Can you please suggest some iconic
    and fan-favorite tracks from the Harry Potter and The Sorcerer''s Stone soundtrack
    that capture a sense of wonder or magic? I''m specifically looking for Harry Potter
    tracks.'
  sentences:
  - 'passage: Gimme More (Glee Cast Version) by Glee Cast | Album: Britney 2.0 | Tags:
    cover party movie song Pop Rock heather morris | 2012'
  - 'passage: Birthmark by Deftones | Album: Adrenaline | Tags: alternative recopilation
    songs alternative rock progressive metal get it right i love this song rap-metal
    misc hard knox i luv u alterindie alternative love play | 1995'
  - 'passage: The Eye of Odin by Trevor Morris | Album: The Vikings | Tags: Classical
    | 2013'
  - 'passage: Vikings Attack Village by Trevor Morris | Album: The Vikings | Tags:
    Classical Soundtracks ost soundtrack | 2013'
  - 'passage: Killing Horik - King Ragnar by Trevor Morris | Album: The Vikings II
    (Original Motion Picture Soundtrack) | Tags: Soundtracks | 2014'
  - 'passage: Vikings Sail Home by Trevor Morris | Album: The Vikings | Tags: Classical
    Soundtracks | 2013'
pipeline_tag: sentence-similarity
library_name: sentence-transformers
---

# SentenceTransformer based on intfloat/multilingual-e5-base

This is a [sentence-transformers](https://www.SBERT.net) model finetuned from [intfloat/multilingual-e5-base](https://huggingface.co/intfloat/multilingual-e5-base). It maps sentences & paragraphs to a 768-dimensional dense vector space and can be used for retrieval.

## Model Details

### Model Description
- **Model Type:** Sentence Transformer
- **Base model:** [intfloat/multilingual-e5-base](https://huggingface.co/intfloat/multilingual-e5-base) <!-- at revision d128750597153bb5987e10b1c3493a34e5a4502a -->
- **Maximum Sequence Length:** 512 tokens
- **Output Dimensionality:** 768 dimensions
- **Similarity Function:** Cosine Similarity
- **Supported Modality:** Text
<!-- - **Training Dataset:** Unknown -->
<!-- - **Language:** Unknown -->
<!-- - **License:** Unknown -->

### Model Sources

- **Documentation:** [Sentence Transformers Documentation](https://sbert.net)
- **Repository:** [Sentence Transformers on GitHub](https://github.com/huggingface/sentence-transformers)
- **Hugging Face:** [Sentence Transformers on Hugging Face](https://huggingface.co/models?library=sentence-transformers)

### Full Model Architecture

```
SentenceTransformer(
  (0): Transformer({'transformer_task': 'feature-extraction', 'modality_config': {'text': {'method': 'forward', 'method_output_name': 'last_hidden_state'}}, 'module_output_name': 'token_embeddings', 'architecture': 'XLMRobertaModel'})
  (1): Pooling({'embedding_dimension': 768, 'pooling_mode': 'mean', 'include_prompt': True})
  (2): Normalize({})
)
```

## Usage

### Direct Usage (Sentence Transformers)

First install the Sentence Transformers library:

```bash
pip install -U sentence-transformers
```
Then you can load this model and run inference.
```python
from sentence_transformers import SentenceTransformer

# Download from the 🤗 Hub
model = SentenceTransformer("sentence_transformers_model_id")
# Run inference
sentences = [
    'query: [PROFILE] 10s · NO · male · Soundtracks · English\n[GOAL] find multiple songs that are popular within specific film or TV show fandoms.  (HL)\n[T2] USER: Yes, "Battle on the Beach" definitely has that intense, dramatic sound from Vikings. It feels like one that would resonate with viewers. How about more of the emotionally powerful or dramatic battle-themed tracks from the Vikings score that resonate with viewers? | REC: Mano e Mano – Trevor Morris | REACTION: liked\n[T4] USER: Vikings Attack Village" is definitely another powerful track from Trevor Morris, keeping that intense feeling going! But I was actually wondering if you could suggest some more highly praised instrumental tracks from the Harry Potter and The Sorcerer\'s Stone album that capture a sense of wonder or magic, like I asked before? | REC: The Sunstone – Trevor Morris | ASST: Awesome! If you\'re still in the mood for that high-energy, battle-ready sound from Trevor Morris, you should check out "The Sunstone." It keeps that intense vibe going strong! | REACTION: rejected\n[T5] USER: The Sunstone" is another strong one from Trevor Morris, and I do like his work. But I\'m still really keen on hearing those iconic and fan-favorite tracks from the Harry Potter and The Sorcerer\'s Stone soundtrack. Can we try for some of those magical, wonder-filled tracks now? | REC: The Eye of Odin – Trevor Morris | ASST: Nice! So glad you\'re loving these! For another powerful and dramatic piece by Trevor Morris from "The Vikings," you might really enjoy "The Eye of Odin." It keeps that intense, sweeping feeling going. | REACTION: rejected\n[NOW] USER: The Eye of Odin" is another good one for that intense Vikings feel, but I really want to switch to Harry Potter now. Can you please suggest some iconic and fan-favorite tracks from the Harry Potter and The Sorcerer\'s Stone soundtrack that capture a sense of wonder or magic? I\'m specifically looking for Harry Potter tracks.',
    'passage: Vikings Sail Home by Trevor Morris | Album: The Vikings | Tags: Classical Soundtracks | 2013',
    'passage: Vikings Attack Village by Trevor Morris | Album: The Vikings | Tags: Classical Soundtracks ost soundtrack | 2013',
]
embeddings = model.encode(sentences)
print(embeddings.shape)
# [3, 768]

# Get the similarity scores for the embeddings
similarities = model.similarity(embeddings, embeddings)
print(similarities)
# tensor([[1.0000, 0.7425, 0.7524],
#         [0.7425, 1.0000, 0.9715],
#         [0.7524, 0.9715, 1.0000]])
```
<!--
### Direct Usage (Transformers)

<details><summary>Click to see the direct usage in Transformers</summary>

</details>
-->

<!--
### Downstream Usage (Sentence Transformers)

You can finetune this model on your own dataset.

<details><summary>Click to expand</summary>

</details>
-->

<!--
### Out-of-Scope Use

*List how the model may foreseeably be misused and address what users ought not to do with the model.*
-->

<!--
## Bias, Risks and Limitations

*What are the known or foreseeable issues stemming from this model? You could also flag here known failure cases or weaknesses of the model.*
-->

<!--
### Recommendations

*What are recommendations with respect to the foreseeable issues? For example, filtering explicit content.*
-->

## Training Details

### Training Dataset

#### Unnamed Dataset

* Size: 46,364 training samples
* Columns: <code>anchor</code>, <code>positive</code>, <code>negative_1</code>, <code>negative_2</code>, <code>negative_3</code>, <code>negative_4</code>, and <code>negative_5</code>
* Approximate statistics based on the first 1000 samples:
  |         | anchor                                                                              | positive                                                                            | negative_1                                                                          | negative_2                                                                          | negative_3                                                                          | negative_4                                                                          | negative_5                                                                          |
  |:--------|:------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------|
  | type    | string                                                                              | string                                                                              | string                                                                              | string                                                                              | string                                                                              | string                                                                              | string                                                                              |
  | details | <ul><li>min: 64 tokens</li><li>mean: 399.3 tokens</li><li>max: 512 tokens</li></ul> | <ul><li>min: 22 tokens</li><li>mean: 55.97 tokens</li><li>max: 140 tokens</li></ul> | <ul><li>min: 25 tokens</li><li>mean: 54.88 tokens</li><li>max: 121 tokens</li></ul> | <ul><li>min: 22 tokens</li><li>mean: 55.32 tokens</li><li>max: 121 tokens</li></ul> | <ul><li>min: 23 tokens</li><li>mean: 55.11 tokens</li><li>max: 152 tokens</li></ul> | <ul><li>min: 23 tokens</li><li>mean: 52.57 tokens</li><li>max: 109 tokens</li></ul> | <ul><li>min: 20 tokens</li><li>mean: 51.76 tokens</li><li>max: 111 tokens</li></ul> |
* Samples:
  | anchor                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | positive                                                                                                                                                                                                                                 | negative_1                                                                                                                                                                                                                                           | negative_2                                                                                                                                                                                                                                      | negative_3                                                                                                                                                                                                                                | negative_4                                                                                                                                                                                                              | negative_5                                                                                                                                                                                                                                                 |
  |:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  | <code>query: [PROFILE] 20s · PL · female · Anglo-American Pop Culture · English<br>[GOAL] find one specific international hit song from the 80s, 90s, or 2000s, remembered for its catchy rhythm, danceability, and a lively, feel-good vibe.  (LH)<br>[NOW] USER: I'm trying to remember a really popular international song from a while back, it was super catchy and made you want to dance.</code>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | <code>passage: Oops!...I Did It Again by Britney Spears \| Album: Oops!... I Did It Again \| Tags: mainstream pop check lyrics true pop eletronica 00s iconic Pop teen pop classic rock female vocals epic \| 2000</code>                | <code>passage: For You From Me by Jon McLaughlin \| Album: Indiana \| Tags: calma emotional yehey nice groove great song like the word from the word you 00s easy listening walk piano \| 2007</code>                                                | <code>passage: Always Be My Baby by Mariah Carey \| Album: Daydream \| Tags: classics easy listening mariah soul sugarsweet nostalgia favorites 90s rnb girls singing songs from back in the day singer-songwriter us number one \| 1995</code> | <code>passage: Gonna Make You Sweat (Everybody Dance Now) by C & C Music Factory \| Album: Super Hits \| Tags: guilty pleasures Dance usa mix cc music factory great song cheesy 90s catchy 80s workout eurodance \| 1990</code>          | <code>passage: Bleeding Me by Godsmack \| Album: IV \| Tags: hard rock heavy tangleica my favourite tracks godsmack niezle hard alternative rock metal 9 lbs hammer best songs ever favourite \| 2006</code>            | <code>passage: Five Ninety by blessthefall \| Album: Witness \| Tags: emocore screamo hardcore Metal blessthefall christian lovee playlist 2011 3 stars songs i never get sick of brodown metal \| 2009</code>                                             |
  | <code>query: [PROFILE] 20s · PL · female · Anglo-American Pop Culture · English
  [GOAL] find one specific international hit song from the 80s, 90s, or 2000s, remembered for its catchy rhythm, danceability, and a lively, feel-good vibe.  (LH)
  [T1] USER: I'm trying to remember a really popular international song from a while back, it was super catchy and made you want to dance. | REC: Oops!...I Did It Again – Britney Spears | ASST: Awesome, glad you liked the George Michael! Sticking with that fun, upbeat 90s pop energy, I think you'll absolutely love "Oops!...I Did It Again" by Britney Spears. It's super iconic and definitely gets you dancing! | REACTION: liked
  [NOW] USER: Oh, Britney is always a classic for dance-pop! This is a great song, and it definitely fits the catchy, danceable vibe. But it's not quite the one I'm thinking of. I feel like the song I remember had an even more distinct, lively, and almost summery feel, and I'm not entirely sure it was sung in English. Do you have anything...</code> | <code>passage: U Can't Touch This by MC Hammer \| Album: Please Hammer Don't Hurt 'Em \| Tags: classics loved cheesy flashback 90s oldies nostalgia old school hip hop favorites stop hammer time comedy positive pop rap \| 1990</code> | <code>passage: One Kiss from You by Britney Spears \| Album: Oops!... I Did It Again \| Tags: mainstream pop guilty pleasures jiab yakk yakk song beautiful dobre ringtones pop masterpiece 00s amazing britney spears dysko american \| 2000</code> | <code>passage: Stronger by Britney Spears \| Album: Oops!... I Did It Again \| Tags: bad girl guilty pleasures female favorite usa soundtrack to my life energetic stronger playback 00s 90s amazing \| 2000</code>                             | <code>passage: Where Are You Now by Britney Spears \| Album: Oops!... I Did It Again \| Tags: beautiful vocal great vocals emotional poptastic longing Pop 00s iconic amazing touching stupid \| 2000</code>                              | <code>passage: Piece of Me by Britney Spears \| Album: Piece Of Me \| Tags: bloodshy and avant energetic loved piece of me provocative glam makes me wanna dance epic hot favorites catchy as hell robyn \| 2007</code> | <code>passage: Trash Tongue Talker by Jack White \| Album: Blunderbuss \| Tags: gr ar blues usa for howisya to hear dauerbeschallung im umerziehungslager fuer nazis alternative rock piano blues-rock third man country rock american rock \| 2012</code> |
  | <code>query: [PROFILE] 20s · PL · female · Anglo-American Pop Culture · English
  [GOAL] find one specific international hit song from the 80s, 90s, or 2000s, remembered for its catchy rhythm, danceability, and a lively, feel-good vibe.  (LH)
  [T1] USER: I'm trying to remember a really popular international song from a while back, it was super catchy and made you want to dance. | REC: Oops!...I Did It Again – Britney Spears | ASST: Awesome, glad you liked the George Michael! Sticking with that fun, upbeat 90s pop energy, I think you'll absolutely love "Oops!...I Did It Again" by Britney Spears. It's super iconic and definitely gets you dancing! | REACTION: liked
  [T2] USER: Oh, Britney is always a classic for dance-pop! This is a great song, and it definitely fits the catchy, danceable vibe. But it's not quite the one I'm thinking of. I feel like the song I remember had an even more distinct, lively, and almost summery feel, and I'm not entirely sure it was sung in English. Do you have anything ...</code> | <code>passage: Gimme Hope Jo'anna by Eddy Grant \| Album: Gimme Hope Jo'Anna \| Tags: reggae-pop Dance party time political oldies 80s Reggae autofahren mit tollen leuten british nostalgia start dancing top artists \| 2015</code>    | <code>passage: Stronger by Britney Spears \| Album: Oops!... I Did It Again \| Tags: bad girl guilty pleasures female favorite usa soundtrack to my life energetic stronger playback 00s 90s amazing \| 2000</code>                                  | <code>passage: Lucky by Britney Spears \| Album: Oops!... I Did It Again \| Tags: guilty pleasures sometimes i have really bad taste female true pop hit alter-ego 00s 90s amazing loves it catchy middle school \| 2000</code>                 | <code>passage: Get Back by Britney Spears \| Album: Blackout \| Tags: danjahandz dark guilty pleasures sex blackout energetic the club strong singer new why on earth is this just a bonus track psychedelic pop eletropop \| 2007</code> | <code>passage: Piece of Me by Britney Spears \| Album: Piece Of Me \| Tags: bloodshy and avant energetic loved piece of me provocative glam makes me wanna dance epic hot favorites catchy as hell robyn \| 2007</code> | <code>passage: Disappear by Original Broadway Cast of Dear Evan Hansen \| Album: Dear Evan Hansen (Original Broadway Cast Recording) \| Tags: broadway dear evan hansen Soundtracks \| 2017</code>                                                         |
* Loss: [<code>MultipleNegativesRankingLoss</code>](https://sbert.net/docs/package_reference/sentence_transformer/losses.html#multiplenegativesrankingloss) with these parameters:
  ```json
  {
      "scale": 20.0,
      "similarity_fct": "cos_sim",
      "gather_across_devices": false,
      "directions": [
          "query_to_doc"
      ],
      "partition_mode": "joint",
      "hardness_mode": null,
      "hardness_strength": 0.0
  }
  ```

### Evaluation Dataset

#### Unnamed Dataset

* Size: 7,352 evaluation samples
* Columns: <code>anchor</code>, <code>positive</code>, <code>negative_1</code>, <code>negative_2</code>, <code>negative_3</code>, <code>negative_4</code>, and <code>negative_5</code>
* Approximate statistics based on the first 1000 samples:
  |         | anchor                                                                              | positive                                                                            | negative_1                                                                          | negative_2                                                                          | negative_3                                                                          | negative_4                                                                          | negative_5                                                                          |
  |:--------|:------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------|
  | type    | string                                                                              | string                                                                              | string                                                                              | string                                                                              | string                                                                              | string                                                                              | string                                                                              |
  | details | <ul><li>min: 58 tokens</li><li>mean: 397.3 tokens</li><li>max: 512 tokens</li></ul> | <ul><li>min: 22 tokens</li><li>mean: 53.18 tokens</li><li>max: 128 tokens</li></ul> | <ul><li>min: 23 tokens</li><li>mean: 53.86 tokens</li><li>max: 128 tokens</li></ul> | <ul><li>min: 24 tokens</li><li>mean: 54.07 tokens</li><li>max: 128 tokens</li></ul> | <ul><li>min: 20 tokens</li><li>mean: 53.51 tokens</li><li>max: 125 tokens</li></ul> | <ul><li>min: 20 tokens</li><li>mean: 53.08 tokens</li><li>max: 125 tokens</li></ul> | <ul><li>min: 23 tokens</li><li>mean: 52.15 tokens</li><li>max: 113 tokens</li></ul> |
* Samples:
  | anchor                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | positive                                                                                                                                                                                                                               | negative_1                                                                                                                                                                                                                                  | negative_2                                                                                                                                                                                                                                 | negative_3                                                                                                                                          | negative_4                                                                                                                                                                                                                                                                                                     | negative_5                                                                                                                                                                                                                                                                                     |
  |:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  | <code>query: [PROFILE] 10s · PL · female · Western · English<br>[GOAL] find multiple songs from alternative rock and rap-rock artists who emerged in the late 2000s to early 2010s, focusing on their distinctive vocal styles and energetic sound.  (HL)<br>[NOW] USER: Show me artists with a mix of heavy and melodic vocals in the alternative rock genre, similar to New Medicine's sound from 'Race You To The Bottom'.</code>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | <code>passage: The Grey by Icon For Hire \| Album: Scripted \| Tags: female artist cross rhythms icon for hire rock rock n roll female vocalist christian rocking out sad alternative female vocalists alternative rock \| 2011</code> | <code>passage: Great Summer by Vance Joy \| Album: Great Summer \| Tags: sad cool Alternative \| 2015</code>                                                                                                                                | <code>passage: This Is The Morning by Club 8 \| Album: Strangely Beautiful \| Tags: pop relaxing title is declarative sunday dieta de martes beatbabebop selection rainy music folk strangely beautiful Electronic Pop Rock \| 2003</code> | <code>passage: Salt by Bad Suns \| Album: Language & Perspective \| Tags: indie pop like2009-2014 Alternative \| 2014</code>                        | <code>passage: Common Reactor by Silversun Pickups \| Album: Carnavas \| Tags: hupin alternative rock epic ansiedade Alternative uppity jesli bede miala syna nazwe go filip chza risoluzione aitchsonic electromellow indie \| 2006</code>                                                                    | <code>passage: Too Bright to See, Too Loud to Hear by Underoath \| Album: Lost In The Sound Of Separation \| Tags: hardcore feeling awesome Metal christian give it a name 2009 divine ambiente post-hardcore Rock relevant magazine heart \| 2008</code>                                      |
  | <code>query: [PROFILE] 10s · PL · female · Western · English<br>[GOAL] find multiple songs from alternative rock and rap-rock artists who emerged in the late 2000s to early 2010s, focusing on their distinctive vocal styles and energetic sound.  (HL)<br>[T1] USER: Show me artists with a mix of heavy and melodic vocals in the alternative rock genre, similar to New Medicine's sound from 'Race You To The Bottom'. \| REC: The Grey – Icon For Hire \| ASST: Awesome, glad you liked "Iodine"! If you're still in the mood for more Icon For Hire, you should definitely check out "The Grey." It's another great one from them that I think you'll really dig! \| REACTION: liked<br>[NOW] USER: Yes, "The Grey" is awesome, just like "Iodine"! Icon For Hire totally fits that vibe. Can you recommend some other energetic tracks from alternative rock or rap-rock bands from that same late 2000s to early 2010s period, focusing on artists with a strong mix of rap and rock vocals, similar to early Hollywood Undead or Linkin Park?</code> | <code>passage: Theatre by Icon For Hire \| Album: Scripted \| Tags: pop punk lovedbyme1 icon for hire rock female vocalist 2010s girls who rock alternative rock Alternative Christian christian rock Rock \| 2011</code>              | <code>passage: Pieces by Icon For Hire \| Album: Scripted \| Tags: pop punk female artist icon for hire rock rock n roll female vocalist rocking out alternative rock Alternative Christian christian rock Rock \| 2011</code>              | <code>passage: Stephen King vs Edgar Allan Poe by Epic Rap Battles of History \| Album: Stephen King vs Edgar Allan Poe \| Tags: Hip-Hop/Rap Comedy \| 2014</code>                                                                         | <code>passage: California by blink-182 \| Album: California \| Tags: we don't need another song about california punk rock Rock \| 2016</code>      | <code>passage: Spring Summer Feeling by Jill Scott \| Album: Beautifully Human: Words and Sounds Vol. 2 \| Tags: slowjam beautiful neo-soul seductive jill scott whistle register hip hopitty jazzy blues quiet storm rhythm and blues personal favourite jill scott-spring summer feeling 2004 \| 2004</code> | <code>passage: Rambling Man by Laura Marling \| Album: I Speak Because I Can \| Tags: interesting sound possibles beautiful sigh and swoon in equal measure andylikes poetpants folk acoustic loveliness makes me want to ride my bike wind and clouds and grass buy banjo \| 2010</code>      |
  | <code>query: [PROFILE] 10s · PL · female · Western · English
  [GOAL] find multiple songs from alternative rock and rap-rock artists who emerged in the late 2000s to early 2010s, focusing on their distinctive vocal styles and energetic sound.  (HL)
  [T1] USER: Show me artists with a mix of heavy and melodic vocals in the alternative rock genre, similar to New Medicine's sound from 'Race You To The Bottom'. | REC: The Grey – Icon For Hire | ASST: Awesome, glad you liked "Iodine"! If you're still in the mood for more Icon For Hire, you should definitely check out "The Grey." It's another great one from them that I think you'll really dig! | REACTION: liked
  [T2] USER: Yes, "The Grey" is awesome, just like "Iodine"! Icon For Hire totally fits that vibe. Can you recommend some other energetic tracks from alternative rock or rap-rock bands from that same late 2000s to early 2010s period, focusing on artists with a strong mix of rap and rock vocals, similar to early Hollywood Undead or Linkin Park? | ...</code>        | <code>passage: Make a Move by Icon For Hire \| Album: Scripted \| Tags: rock alternativo pop punk cross rhythms icon for hire female alternative rock 2011 2013 amazing alternative metal rock female vocalist \| 2011</code>          | <code>passage: Get Well by Icon For Hire \| Album: Scripted \| Tags: lovedbyme1 icon for hire energetic alternative rock amazing listen to later rock female vocalist rocking out Alternative post-hardcore female vocalists \| 2011</code> | <code>passage: Bedrock Anthem by "Weird Al" Yankovic \| Album: Alapalooza \| Tags: javajustice looney covers loved satire 90s spoof Comedy tdident 5 times or less zajebiste american \| 1993</code>                                       | <code>passage: Spotting Movement by Harry Gregson-Williams \| Album: The Martian: Original Motion Picture Score \| Tags: Soundtracks \| 2015</code> | <code>passage: Up All Night by Nicki Minaj \| Album: Thank Me Later \| Tags: thats my jam Hip-Hop/Rap drake nicki minaj dance hip-hop featuring rap R&B/Soul \| 2010</code>                                                                                                                                    | <code>passage: Street Struck by Big L \| Album: Lifestylez Ov Da Poor & Dangerous \| Tags: strictly for the undergound good ol days east coast rap knowledge encouragement kss1984 - loved finesse and kane meets evil interesting life story beatz n rhymes heisse scheibe rip \| 1995</code> |
* Loss: [<code>MultipleNegativesRankingLoss</code>](https://sbert.net/docs/package_reference/sentence_transformer/losses.html#multiplenegativesrankingloss) with these parameters:
  ```json
  {
      "scale": 20.0,
      "similarity_fct": "cos_sim",
      "gather_across_devices": false,
      "directions": [
          "query_to_doc"
      ],
      "partition_mode": "joint",
      "hardness_mode": null,
      "hardness_strength": 0.0
  }
  ```

### Training Hyperparameters
#### Non-Default Hyperparameters

- `num_train_epochs`: 5
- `learning_rate`: 0.0001
- `lr_scheduler_type`: cosine
- `warmup_steps`: 200
- `gradient_accumulation_steps`: 4
- `gradient_checkpointing`: True
- `remove_unused_columns`: False

#### All Hyperparameters
<details><summary>Click to expand</summary>

- `per_device_train_batch_size`: 8
- `num_train_epochs`: 5
- `max_steps`: -1
- `learning_rate`: 0.0001
- `lr_scheduler_type`: cosine
- `lr_scheduler_kwargs`: None
- `warmup_steps`: 200
- `optim`: adamw_torch_fused
- `optim_args`: None
- `weight_decay`: 0.0
- `adam_beta1`: 0.9
- `adam_beta2`: 0.999
- `adam_epsilon`: 1e-08
- `optim_target_modules`: None
- `gradient_accumulation_steps`: 4
- `average_tokens_across_devices`: True
- `max_grad_norm`: 1.0
- `label_smoothing_factor`: 0.0
- `bf16`: False
- `fp16`: False
- `bf16_full_eval`: False
- `fp16_full_eval`: False
- `tf32`: None
- `gradient_checkpointing`: True
- `gradient_checkpointing_kwargs`: None
- `torch_compile`: False
- `torch_compile_backend`: None
- `torch_compile_mode`: None
- `use_liger_kernel`: False
- `liger_kernel_config`: None
- `use_cache`: False
- `neftune_noise_alpha`: None
- `torch_empty_cache_steps`: None
- `auto_find_batch_size`: False
- `log_on_each_node`: True
- `logging_nan_inf_filter`: True
- `include_num_input_tokens_seen`: no
- `log_level`: passive
- `log_level_replica`: warning
- `disable_tqdm`: False
- `project`: huggingface
- `trackio_space_id`: None
- `trackio_bucket_id`: None
- `trackio_static_space_id`: None
- `per_device_eval_batch_size`: 8
- `prediction_loss_only`: True
- `eval_on_start`: False
- `eval_do_concat_batches`: True
- `eval_use_gather_object`: False
- `eval_accumulation_steps`: None
- `include_for_metrics`: []
- `batch_eval_metrics`: False
- `save_only_model`: False
- `save_on_each_node`: False
- `enable_jit_checkpoint`: False
- `push_to_hub`: False
- `hub_private_repo`: None
- `hub_model_id`: None
- `hub_strategy`: every_save
- `hub_always_push`: False
- `hub_revision`: None
- `load_best_model_at_end`: False
- `ignore_data_skip`: False
- `restore_callback_states_from_checkpoint`: False
- `full_determinism`: False
- `seed`: 42
- `data_seed`: None
- `use_cpu`: False
- `accelerator_config`: {'split_batches': False, 'dispatch_batches': None, 'even_batches': True, 'use_seedable_sampler': True, 'non_blocking': False, 'gradient_accumulation_kwargs': None}
- `parallelism_config`: None
- `dataloader_drop_last`: False
- `dataloader_num_workers`: 0
- `dataloader_pin_memory`: True
- `dataloader_persistent_workers`: False
- `dataloader_prefetch_factor`: None
- `remove_unused_columns`: False
- `label_names`: None
- `train_sampling_strategy`: random
- `length_column_name`: length
- `ddp_find_unused_parameters`: None
- `ddp_bucket_cap_mb`: None
- `ddp_broadcast_buffers`: False
- `ddp_static_graph`: None
- `ddp_backend`: None
- `ddp_timeout`: 1800
- `fsdp`: []
- `fsdp_config`: {'min_num_params': 0, 'xla': False, 'xla_fsdp_v2': False, 'xla_fsdp_grad_ckpt': False}
- `deepspeed`: None
- `debug`: []
- `skip_memory_metrics`: True
- `do_predict`: False
- `resume_from_checkpoint`: None
- `warmup_ratio`: None
- `local_rank`: -1
- `prompts`: None
- `batch_sampler`: batch_sampler
- `multi_dataset_batch_sampler`: proportional
- `router_mapping`: {}
- `learning_rate_mapping`: {}

</details>

### Training Logs
| Epoch  | Step | Training Loss | Validation Loss |
|:------:|:----:|:-------------:|:---------------:|
| 0.0690 | 100  | 3.1462        | -               |
| 0.1380 | 200  | 2.3295        | 2.3213          |
| 0.2070 | 300  | 2.2482        | -               |
| 0.2761 | 400  | 2.2022        | 2.2107          |
| 0.3451 | 500  | 2.1915        | -               |
| 0.4141 | 600  | 2.1447        | 2.1830          |
| 0.4831 | 700  | 2.1312        | -               |
| 0.5521 | 800  | 2.0957        | 2.1634          |
| 0.6211 | 900  | 2.1021        | -               |
| 0.6901 | 1000 | 2.0911        | 2.1414          |
| 0.7591 | 1100 | 2.0501        | -               |
| 0.8282 | 1200 | 2.0580        | 2.1292          |
| 0.8972 | 1300 | 2.0143        | -               |
| 0.9662 | 1400 | 2.0117        | 2.0973          |
| 1.0352 | 1500 | 2.0201        | -               |
| 1.1042 | 1600 | 1.9690        | 2.1017          |
| 1.1732 | 1700 | 1.9875        | -               |
| 1.2422 | 1800 | 1.9674        | 2.0935          |
| 1.3112 | 1900 | 1.9557        | -               |
| 1.3803 | 2000 | 1.9818        | 2.0770          |
| 1.4493 | 2100 | 1.9832        | -               |
| 1.5183 | 2200 | 1.9975        | 2.0705          |
| 1.5873 | 2300 | 1.9603        | -               |
| 1.6563 | 2400 | 1.9486        | 2.0700          |
| 1.7253 | 2500 | 1.9494        | -               |
| 1.7943 | 2600 | 1.9861        | 2.0511          |
| 1.8634 | 2700 | 1.9647        | -               |
| 1.9324 | 2800 | 1.9735        | 2.0350          |


### Training Time
- **Training**: 10.2 hours
- **Evaluation**: 2.9 hours
- **Total**: 13.1 hours

### Framework Versions
- Python: 3.11.15
- Sentence Transformers: 5.4.1
- Transformers: 5.7.0
- PyTorch: 2.11.0
- Accelerate: 1.13.0
- Datasets: 4.8.5
- Tokenizers: 0.22.2

## Citation

### BibTeX

#### Sentence Transformers
```bibtex
@inproceedings{reimers-2019-sentence-bert,
    title = "Sentence-BERT: Sentence Embeddings using Siamese BERT-Networks",
    author = "Reimers, Nils and Gurevych, Iryna",
    booktitle = "Proceedings of the 2019 Conference on Empirical Methods in Natural Language Processing",
    month = "11",
    year = "2019",
    publisher = "Association for Computational Linguistics",
    url = "https://arxiv.org/abs/1908.10084",
}
```

#### MultipleNegativesRankingLoss
```bibtex
@misc{oord2019representationlearningcontrastivepredictive,
      title={Representation Learning with Contrastive Predictive Coding},
      author={Aaron van den Oord and Yazhe Li and Oriol Vinyals},
      year={2019},
      eprint={1807.03748},
      archivePrefix={arXiv},
      primaryClass={cs.LG},
      url={https://arxiv.org/abs/1807.03748},
}
```

<!--
## Glossary

*Clearly define terms in order to be accessible across audiences.*
-->

<!--
## Model Card Authors

*Lists the people who create the model card, providing recognition and accountability for the detailed work that goes into its construction.*
-->

<!--
## Model Card Contact

*Provides a way for people who have updates to the Model Card, suggestions, or questions, to contact the Model Card authors.*
-->