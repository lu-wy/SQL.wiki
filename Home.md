USE [PGV]
GO
/****** Object:  Table [dbo].[genresDetails]    Script Date: 27.05.2026 12:07:13 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[genresDetails](
	[name] [nvarchar](200) NOT NULL,
	[description] [nvarchar](max) NULL
) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]
GO
/****** Object:  Table [dbo].[movies]    Script Date: 27.05.2026 12:07:13 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[movies](
	[title] [nvarchar](50) NOT NULL,
	[overview] [nvarchar](650) NOT NULL
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[movies2]    Script Date: 27.05.2026 12:07:13 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[movies2](
	[title] [nvarchar](50) NOT NULL,
	[overview] [nvarchar](max) NULL,
	[genres] [nvarchar](max) NULL,
	[objId] [int] IDENTITY(1,1) NOT NULL
) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]
GO
/****** Object:  Table [dbo].[objects]    Script Date: 27.05.2026 12:07:13 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[objects](
	[objId] [int] NOT NULL,
	[keyword] [nvarchar](50) NOT NULL,
PRIMARY KEY CLUSTERED 
(
	[objId] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
INSERT [dbo].[genresDetails] ([name], [description]) VALUES (N'Action', N'Action films are high-energy, fast-paced movies centered around physical feats, stunts, chases, explosions, battles, fights, and confrontations. The protagonist typically faces overwhelming odds, dangerous enemies, and life-threatening situations. These movies prioritize excitement and spectacle, often featuring heroic characters who must overcome obstacles through physical strength, combat skills, and determination. Action sequences are carefully choreographed to create adrenaline-pumping moments that keep viewers on the edge of their seats. Common elements include car chases, gunfights, martial arts, explosions, rescue missions, and climactic showdowns between good and evil. The plot often serves as a framework for spectacular set pieces. Examples include superhero films, spy thrillers like James Bond, martial arts epics, military adventures, and franchise blockbusters.')
GO
INSERT [dbo].[genresDetails] ([name], [description]) VALUES (N'Adventure', N'Adventure films transport audiences on exciting journeys, quests, expeditions, or voyages to exotic, dangerous, or mysterious locations. The central narrative follows heroes who leave their ordinary lives behind to seek treasure, discover lost civilizations, explore uncharted territories, or achieve a significant goal. These movies emphasize exploration, discovery, risk-taking, and the triumph of human spirit against nature and adversity. Adventure stories often feature elements like maps, riddles, ancient prophecies, hidden temples, jungle treks, desert crossings, mountain climbing, sea voyages, or lost worlds. The protagonist uses courage, resourcefulness, wit, and physical endurance to overcome obstacles. Unlike pure action films, adventure movies focus more on the journey itself, the wonders encountered along the way, and the personal growth of characters. Themes include friendship, loyalty, perseverance, and the tension between civilization and wilderness. Classic examples include Indiana Jones, The Lord of the Rings, Jurassic Park, The Goonies, Pirates of the Caribbean, and treasure hunt stories.')
GO
INSERT [dbo].[genresDetails] ([name], [description]) VALUES (N'Fantasy', N'Fantasy films transport viewers to imaginary worlds where magic, mythical creatures, supernatural forces, and impossible events are real and central to the narrative. These movies break the laws of physics and nature, introducing elements like wizards, dragons, elves, dwarves, talking animals, enchanted objects, prophecies, curses, spells, potions, parallel dimensions, and mythological beings. Fantasy stories often follow heroes on epic quests to defeat dark lords, recover magical artifacts, break curses, restore balance between good and evil, or fulfill destinies. The genre draws heavily from mythology, folklore, fairy tales, religious symbolism, and legends. World-building is crucial, with detailed societies, histories, languages, magical systems, and cosmic conflicts. Fantasy explores themes of destiny, sacrifice, the corruption of power, redemption, and the eternal struggle between light and darkness. Unlike science fiction which attempts to explain phenomena through technology, fantasy embraces the unexplainable and mystical. Examples include Harry Potter, The Lord of the Rings, The Chronicles of Narnia, Pan''s Labyrinth, The Princess Bride, Howl''s Moving Castle, and fairy tale adaptations.')
GO
INSERT [dbo].[genresDetails] ([name], [description]) VALUES (N'Science Fiction', N'Science fiction films explore speculative concepts rooted in real or imagined scientific principles, advanced technology, and futuristic settings. The genre examines humanity''s relationship with innovation, often asking "what if" questions about space exploration, time travel, artificial intelligence, genetic engineering, parallel universes, extraterrestrial life, cybernetics, virtual reality, post-apocalyptic worlds, and dystopian societies. Sci-fi movies use scientific concepts not just as backdrops but as integral plot devices that drive conflict and philosophical inquiry. Common themes include the ethical implications of technology, the nature of consciousness, contact with alien civilizations, environmental collapse, social control, transhumanism, simulated reality, and the consequences of playing god. Unlike fantasy which embraces magic, science fiction attempts to ground its premises in plausible or extrapolated science. Subgenres include hard sci-fi (scientifically accurate), space opera (epic interstellar adventures), cyberpunk (high-tech, low-life futures), dystopian (oppressive societies), time travel paradoxes, and alien invasion. Examples include Blade Runner, The Matrix, 2001: A Space Odyssey, Star Wars, Interstellar, Arrival, Dune, Inception, and The Martian.')
GO
INSERT [dbo].[genresDetails] ([name], [description]) VALUES (N'Crime', N'Crime films center on illegal activities, criminal enterprises, law enforcement investigations, and the moral complexities of justice and transgression. The genre encompasses gangster stories, heist thrillers, detective procedurals, courtroom dramas, film noir, and organized crime epics. These movies explore the psychology of criminals, the methods of detection, corruption within systems, and the blurred lines between right and wrong. Crime narratives often follow anti-heroes, morally ambiguous protagonists, or dedicated lawmen pursuing justice against overwhelming odds. Common elements include robberies, murders, conspiracies, undercover operations, interrogations, trials, double-crosses, and the consequences of violence. Themes include loyalty, betrayal, greed, redemption, the cycle of poverty and crime, police brutality, systemic injustice, and the seductive allure of power and wealth. Unlike pure action films, crime movies emphasize tension, atmosphere, dialogue, and moral complexity over spectacle. Examples include The Godfather, Pulp Fiction, Heat, The Departed, Se7en, Goodfellas, Scarface, L.A. Confidential, and The Usual Suspects.')
GO
INSERT [dbo].[genresDetails] ([name], [description]) VALUES (N'Drama', N'Drama films focus on realistic character development, emotional journeys, interpersonal conflicts, and serious themes drawn from everyday life. The genre prioritizes authentic performances, nuanced dialogue, and gradual revelation of character over spectacle or plot mechanics. Dramas explore the human condition: love, loss, grief, ambition, betrayal, prejudice, addiction, illness, poverty, family dysfunction, social injustice, mortality, and moral dilemmas. These movies often feature ordinary people facing extraordinary circumstances or difficult choices that reveal their true nature. Unlike melodrama which exaggerates emotion, drama aims for restraint, naturalism, and psychological depth. The pacing is typically slower, allowing space for subtle gestures, meaningful glances, and quiet moments of reflection. Dramas can be set in any time period or social context but always prioritize emotional truth over entertainment. Subgenres include period dramas (historical settings), legal dramas (courtroom tension), medical dramas (healthcare ethics), and family dramas (domestic conflicts). Examples include The Shawshank Redemption, Forrest Gump, The Social Network, Marriage Story, Moonlight, Manchester by the Sea, 12 Years a Slave, and The Pursuit of Happyness.')
GO
INSERT [dbo].[genresDetails] ([name], [description]) VALUES (N'Thriller', N'Thriller films are designed to create intense feelings of suspense, excitement, tension, anxiety, surprise, anticipation, and unease throughout the viewing experience. The genre manipulates audience emotions through mystery, psychological manipulation, escalating stakes, ticking clocks, hidden identities, conspiracies, cat-and-mouse chases, and life-or-death situations. Thrillers keep viewers guessing about outcomes, character motivations, plot twists, and the true nature of threats. Unlike horror which aims to terrify, thrillers generate sustained anxiety and cognitive engagement. Subgenres include psychological thrillers (focusing on unstable minds and mental manipulation), crime thrillers (criminals pursued or investigating), spy thrillers (espionage and international deception), legal thrillers (courtroom tension and justice), political thrillers (government conspiracies and cover-ups), and action thrillers (intense danger with physical confrontation). Common elements include innocent protagonists targeted by powerful forces, obsessive antagonists, unreliable narrators, plot twists, escape sequences, and climactic reveals. Examples include The Silence of the Lambs, Se7en, Gone Girl, Prisoners, Shutter Island, North by Northwest, The Girl with the Dragon Tattoo, Zodiac, and Parasite.')
GO
INSERT [dbo].[genresDetails] ([name], [description]) VALUES (N'Animation', N'Animation is a filmmaking technique that creates the illusion of movement through sequential images, drawings, computer-generated imagery, puppetry, claymation, or stop-motion photography. Unlike live-action films, animated movies can depict impossible scenarios, surreal environments, stylized aesthetics, and characters with exaggerated expressions or physics-defying abilities. The medium allows complete artistic freedom in visual design, color palette, camera movement, and world-building. Animated films span all genres: comedy, adventure, fantasy, drama, horror, science fiction, musical, and even documentary. While traditionally associated with children''s entertainment, animation increasingly addresses mature themes, sophisticated storytelling, and complex emotions. Key techniques include traditional hand-drawn animation (2D, cel animation), CGI (computer-generated imagery, like Pixar and DreamWorks), rotoscoping (tracing live-action footage), cutout animation (paper or fabric pieces), claymation (stop-motion with clay figures), and experimental forms. Animation excels at visual metaphor, emotional amplification through stylization, creating empathy for non-human characters, and exploring abstract concepts. Examples include Spirited Away, The Lion King, Wall-E, Spider-Man: Into the Spider-Verse, Toy Story, Fantasia, Persepolis, and Anomalisa. The medium demands extraordinary patience and attention to detail, often requiring years to produce feature-length works.')
GO
INSERT [dbo].[genresDetails] ([name], [description]) VALUES (N'Family', N'Family films are specifically designed to entertain audiences of all ages simultaneously, from young children to grandparents, without alienating any demographic. These movies balance simple, accessible stories with sophisticated humor and emotional depth that adults can appreciate. Family films typically avoid graphic violence, explicit language, sexual content, and disturbing themes, focusing instead on wholesome values, positive messages, gentle comedy, heartwarming relationships, and exciting but non-threatening adventures. Common themes include friendship, courage, honesty, loyalty, teamwork, acceptance of differences, the importance of family, believing in oneself, embracing individuality, forgiveness, and the triumph of good over evil. The genre includes live-action and animated works across various subgenres: musicals, comedies, adventures, fantasies, talking animal stories, holiday specials, fairy tale adaptations, and coming-of-age tales. Unlike children''s media that talks down to young audiences, quality family films respect viewers'' intelligence while maintaining appropriate content for all ages. Examples include The Wizard of Oz, E.T. the Extra-Terrestrial, The Princess Bride, Home Alone, Paddington, The Muppets, the Harry Potter series (early films), Frozen, The Incredibles, Mary Poppins, and classic Disney films like The Jungle Book and The Lion King. These movies create shared viewing experiences that bring families together and often contain valuable life lessons.')
GO
INSERT [dbo].[genresDetails] ([name], [description]) VALUES (N'Western', N'Western films are set primarily in the American Old West during the late 19th century (approximately 1865-1900), exploring the frontier experience, manifest destiny, lawlessness, civilization versus wilderness, and the mythic American identity. The genre features iconic imagery: cowboys, gunfighters, sheriffs, outlaws, saloons, stagecoaches, covered wagons, horse-mounted lawmen, cattle drives, railroad expansion, frontier towns, desert landscapes, sweeping prairies, and standoffs at high noon. Westerns explore themes of honor, revenge, justice, isolation, redemption, masculinity, the cost of violence, and the tension between individual freedom and community responsibility. Protagonists are often morally complex loners, ex-gunslingers, lawmen, bounty hunters, or settlers who operate outside social structures but maintain a personal code of ethics. Common narratives involve land disputes, cattle rustling, bank robberies, conflicts with Native Americans, corrupt officials, bounty hunters, range wars, revenge quests, and the arrival of law and order in lawless territories. The genre evolved from early heroic cowboys (John Wayne era) to revisionist Westerns that question American mythology, portray Native perspectives with nuance, explore the psychological toll of violence, or deconstruct heroic archetypes. Spaghetti Westerns (Italian-produced, stylized, morally ambiguous) represent another significant subgenre. Examples include The Good, the Bad and the Ugly, Unforgiven, True Grit, Butch Cassidy and the Sundance Kid, Stagecoach, The Searchers, Django Unchained, Once Upon a Time in the West, and No Country for Old Men (neo-Western). The Western has influenced global cinema and continues to appear in neo-Westerns set in contemporary times.')
GO
INSERT [dbo].[genresDetails] ([name], [description]) VALUES (N'Comedy', N'Comedy films are designed specifically to provoke laughter, amusement, and entertainment through humor, exaggerated situations, witty dialogue, absurd scenarios, physical gags, wordplay, irony, parody, satire, and character-driven foolishness. The genre prioritizes creating joy and levity over suspense, drama, or intellectual challenge. Comedy operates through various mechanisms: mistaken identities, awkward social encounters, romantic misunderstandings, race-against-time complications, fish-out-of-water scenarios, slapstick violence without consequences, clever linguistic tricks, observational humor about everyday life, and irreverent takes on serious subjects. Subgenres include romantic comedy (rom-com: love complicated by humorous obstacles), slapstick (physical comedy, pratfalls, pie fights, exaggerated reactions), screwball (fast-paced, witty banter between eccentric characters), black comedy (dark humor about taboo subjects like death, illness, or tragedy), parody (mocking other films, genres, or cultural phenomena), satire (critiquing society, politics, or human behavior through exaggeration and ridicule), and situational comedy (humor arising from specific settings like workplaces, families, or social groups). Unlike drama which seeks emotional truth, comedy finds entertainment in exaggeration, absurdity, and the ridiculous aspects of human behavior. The genre can be lighthearted and family-friendly or edgy and adult-oriented. Examples include Airplane!, Groundhog Day, Bridesmaids, Some Like It Hot, The Big Lebowski, Superbad, Monty Python and the Holy Grail, Annie Hall, Dumb and Dumber, and The Hangover.')
GO
INSERT [dbo].[genresDetails] ([name], [description]) VALUES (N'Romance', N'Romance films center on love stories, emotional relationships, and romantic connections between characters. These movies explore themes of attraction, passion, commitment, heartbreak, and the journey toward finding or losing love. Romance can be combined with other genres like comedy (romantic comedy), drama (romantic drama), fantasy, or historical settings. Common elements include first meetings, obstacles to love, grand gestures, misunderstandings, declarations of feelings, weddings, or bittersweet endings. The genre prioritizes emotional resonance, chemistry between actors, and the universal human desire for connection. Examples include Titanic, The Notebook, Pride and Prejudice, La La Land, When Harry Met Sally, and Casablanca. Romance films often explore class differences, family pressures, timing, fate versus choice, and personal growth through relationships.')
GO
INSERT [dbo].[genresDetails] ([name], [description]) VALUES (N'Horror', N'Horror films are designed to frighten, terrify, shock, disturb, or disgust audiences through the exploration of primal fears, nightmares, and the macabre. The genre creates intense feelings of dread, anxiety, suspense, and terror using supernatural elements (ghosts, demons, monsters), psychological manipulation (paranoia, madness, isolation), or realistic threats (serial killers, home invasions, diseases). Common horror subgenres include slasher (follow victims being hunted by a killer), supernatural (possessions, haunted houses, demons), psychological (mind-bending terror, unreliable narrators), body horror (gore, mutation, disease), found footage (first-person documentary style), folk horror (rural, ancient traditions), and zombie apocalypse (undead outbreaks). Horror employs techniques like jump scares, eerie sound design, shadowy lighting, gore effects, suspenseful pacing, and disturbing imagery. Unlike thrillers which generate tension, horror aims to provoke visceral fear and lingering unease. Examples include The Shining, The Exorcist, Halloween, A Nightmare on Elm Street, Get Out, Hereditary, The Conjuring, World War Z, and Alien.')
GO
INSERT [dbo].[genresDetails] ([name], [description]) VALUES (N'Mystery', N'Mystery films focus on solving a crime, puzzle, or unexplained event, typically following a detective, amateur investigator, or ordinary person drawn into an enigma. The genre emphasizes suspense, deduction, clues, red herrings, plot twists, and the gradual revelation of truth. Audiences engage by piecing together information alongside the protagonist, often leading to a surprising resolution. Mystery subgenres include whodunit (who committed the crime?), noir (dark, cynical detective stories), locked-room (impossible crime scenes), cozy mysteries (lighthearted, small-town settings), police procedurals (law enforcement investigation), and amateur detective (non-professional solving crimes). Key elements include interrogations, evidence collection, forensic analysis, hidden motives, unexpected betrayals, and climactic reveals of the culprit. Unlike thrillers which focus on danger and action, mysteries prioritize intellectual engagement and discovery. Examples include The Girl with the Dragon Tattoo, Knives Out, Se7en, The Usual Suspects, The Maltese Falcon, Murder on the Orient Express, Zodiac, and Gone Girl. Mystery often overlaps with crime, thriller, drama, and noir genres.')
GO
INSERT [dbo].[movies] ([title], [overview]) VALUES (N'Avatar', N'In the 22nd century, a paraplegic Marine is dispatched to the moon Pandora on a unique mission, but becomes torn between following orders and protecting an alien civilization.')
GO
INSERT [dbo].[movies] ([title], [overview]) VALUES (N'Pirates of the Caribbean: At Worlds End', N'Captain Barbossa, long believed to be dead, has come back to life and is headed to the edge of the Earth with Will Turner and Elizabeth Swann. But nothing is quite as it seems.')
GO
INSERT [dbo].[movies] ([title], [overview]) VALUES (N'Spectre', N'A cryptic message from Bondﾒs past sends him on a trail to uncover a sinister organization. While M battles political forces to keep the secret service alive, Bond peels back the layers of deceit to reveal the terrible truth behind SPECTRE.')
GO
INSERT [dbo].[movies] ([title], [overview]) VALUES (N'The Dark Knight Rises', N'Following the death of District Attorney Harvey Dent, Batman assumes responsibility for Dents crimes to protect the late attorneys reputation and is subsequently hunted by the Gotham City Police Department. Eight years later, Batman encounters the mysterious Selina Kyle and the villainous Bane, a new terrorist leader who overwhelms Gothams finest. The Dark Knight resurfaces to protect a city that has branded him an enemy.')
GO
INSERT [dbo].[movies] ([title], [overview]) VALUES (N'John Carter', N'John Carter is a war-weary, former military captain whos inexplicably transported to the mysterious and exotic planet of Barsoom (Mars) and reluctantly becomes embroiled in an epic conflict. Its a world on the brink of collapse, and Carter rediscovers his humanity when he realizes the survival of Barsoom and its people rests in his hands.')
GO
INSERT [dbo].[movies] ([title], [overview]) VALUES (N'Spider-Man 3', N'The seemingly invincible Spider-Man goes up against an all-new crop of villain ﾖ including the shape-shifting Sandman. While Spider-Manﾒs superpowers are altered by an alien organism, his alter ego, Peter Parker, deals with nemesis Eddie Brock and also gets caught up in a love triangle.')
GO
INSERT [dbo].[movies] ([title], [overview]) VALUES (N'Tangled', N'When the kingdoms most wanted-and most charming-bandit Flynn Rider hides out in a mysterious tower, hes taken hostage by Rapunzel, a beautiful and feisty tower-bound teen with 70 feet of magical, golden hair. Flynns curious captor, whos looking for her ticket out of the tower where shes been locked away for years, strikes a deal with the handsome thief and the unlikely duo sets off on an action-packed escapade, complete with a super-cop horse, an over-protective chameleon and a gruff gang of pub thugs.')
GO
INSERT [dbo].[movies] ([title], [overview]) VALUES (N'Avengers: Age of Ultron', N'When Tony Stark tries to jumpstart a dormant peacekeeping program, things go awry and Earthﾒs Mightiest Heroes are put to the ultimate test as the fate of the planet hangs in the balance. As the villainous Ultron emerges, it is up to The Avengers to stop him from enacting his terrible plans, and soon uneasy alliances and unexpected action pave the way for an epic and unique global adventure.')
GO
INSERT [dbo].[movies] ([title], [overview]) VALUES (N'Harry Potter and the Half-Blood Prince', N'As Harry begins his sixth year at Hogwarts, he discovers an old book marked as Property of the Half-Blood Prince, and begins to learn more about Lord Voldemorts dark past.')
GO
INSERT [dbo].[movies] ([title], [overview]) VALUES (N'Batman v Superman: Dawn of Justice', N'Fearing the actions of a god-like Super Hero left unchecked, Gotham Cityﾒs own formidable, forceful vigilante takes on Metropolisﾒs most revered, modern-day savior, while the world wrestles with what sort of hero it really needs. And with Batman and Superman at war with one another, a new threat quickly arises, putting mankind in greater danger than itﾒs ever known before.')
GO
INSERT [dbo].[movies] ([title], [overview]) VALUES (N'Superman Returns', N'Superman returns to discover his 5-year absence has allowed Lex Luthor to walk free, and that those he was closest too felt abandoned and have moved on. Luthor plots his ultimate revenge that could see millions killed and change the face of the planet forever, as well as ridding himself of the Man of Steel.')
GO
INSERT [dbo].[movies] ([title], [overview]) VALUES (N'Quantum of Solace', N'Quantum of Solace continues the adventures of James Bond after Casino Royale. Betrayed by Vesper, the woman he loved, 007 fights the urge to make his latest mission personal. Pursuing his determination to uncover the truth, Bond and M interrogate Mr. White, who reveals that the organization that blackmailed Vesper is far more complex and dangerous than anyone had imagined.')
GO
INSERT [dbo].[movies] ([title], [overview]) VALUES (N'Pirates of the Caribbean: Dead Mans Chest', N'Captain Jack Sparrow works his way out of a blood debt with the ghostly Davey Jones, he also attempts to avoid eternal damnation.')
GO
INSERT [dbo].[movies] ([title], [overview]) VALUES (N'The Lone Ranger', N'The Texas Rangers chase down a gang of outlaws led by Butch Cavendish, but the gang ambushes the Rangers, seemingly killing them all. One survivor is found, however, by an American Indian named Tonto, who nurses him back to health. The Ranger, donning a mask and riding a white stallion named Silver, teams up with Tonto to bring the unscrupulous gang and others of that ilk to justice.')
GO
INSERT [dbo].[movies] ([title], [overview]) VALUES (N'Man of Steel', N'A young boy learns that he has extraordinary powers and is not of this earth. As a young man, he journeys to discover where he came from and what he was sent here to do. But the hero in him must emerge if he is to save the world from annihilation and become the symbol of hope for all mankind.')
GO
INSERT [dbo].[movies] ([title], [overview]) VALUES (N'The Chronicles of Narnia: Prince Caspian', N'One year after their incredible adventures in the Lion, the Witch and the Wardrobe, Peter, Edmund, Lucy and Susan Pevensie return to Narnia to aid a young prince whose life has been threatened by the evil King Miraz. Now, with the help of a colorful cast of new characters, including Trufflehunter the badger and Nikabrik the dwarf, the Pevensie clan embarks on an incredible quest to ensure that Narnia is returned to its rightful heir.')
GO
INSERT [dbo].[movies] ([title], [overview]) VALUES (N'The Avengers', N'When an unexpected enemy emerges and threatens global safety and security, Nick Fury, director of the international peacekeeping agency known as S.H.I.E.L.D., finds himself in need of a team to pull the world back from the brink of disaster. Spanning the globe, a daring recruitment effort begins!')
GO
INSERT [dbo].[movies] ([title], [overview]) VALUES (N'Pirates of the Caribbean: On Stranger Tides', N'Captain Jack Sparrow crosses paths with a woman from his past, and hes not sure if its love -- or if shes a ruthless con artist whos using him to find the fabled Fountain of Youth. When she forces him aboard the Queen Annes Revenge, the ship of the formidable pirate Blackbeard, Jack finds himself on an unexpected adventure in which he doesnt know who to fear more: Blackbeard or the woman from his past.')
GO
INSERT [dbo].[movies] ([title], [overview]) VALUES (N'Men in Black 3', N'Agents J (Will Smith) and K (Tommy Lee Jones) are back...in time. J has seen some inexplicable things in his 15 years with the Men in Black, but nothing, not even aliens, perplexes him as much as his wry, reticent partner. But when Ks life and the fate of the planet are put at stake, Agent J will have to travel back in time to put things right. J discovers that there are secrets to the universe that K never told him - secrets that will reveal themselves as he teams up with the young Agent K (Josh Brolin) to save his partner, the agency, and the future of humankind.')
GO
INSERT [dbo].[movies] ([title], [overview]) VALUES (N'The Hobbit: The Battle of the Five Armies', N'Immediately after the events of The Desolation of Smaug, Bilbo and the dwarves try to defend Erebors mountain of treasure from others who claim it: the men of the ruined Laketown and the elves of Mirkwood. Meanwhile an army of Orcs led by Azog the Defiler is marching on Erebor, fueled by the rise of the dark lord Sauron. Dwarves, elves and men must unite, and the hope for Middle-Earth falls into Bilbos hands.')
GO
INSERT [dbo].[movies] ([title], [overview]) VALUES (N'The Amazing Spider-Man', N'Peter Parker is an outcast high schooler abandoned by his parents as a boy, leaving him to be raised by his Uncle Ben and Aunt May. Like most teenagers, Peter is trying to figure out who he is and how he got to be the person he is today. As Peter discovers a mysterious briefcase that belonged to his father, he begins a quest to understand his parents disappearance ﾖ leading him directly to Oscorp and the lab of Dr. Curt Connors, his fathers former partner. As Spider-Man is set on a collision course with Connors alter ego, The Lizard, Peter will make life-altering choices to use his powers and shape his destiny to become a hero.')
GO
INSERT [dbo].[movies] ([title], [overview]) VALUES (N'Robin Hood', N'When soldier Robin happens upon the dying Robert of Loxley, he promises to return the mans sword to his family in Nottingham. There, he assumes Roberts identity romances his widow, Marion and draws the ire of the towns sheriff and King Johns henchman, Godfrey.')
GO
INSERT [dbo].[movies] ([title], [overview]) VALUES (N'The Hobbit: The Desolation of Smaug', N'The Dwarves, Bilbo and Gandalf have successfully escaped the Misty Mountains, and Bilbo has gained the One Ring. They all continue their journey to get their gold back from the Dragon, Smaug.')
GO
INSERT [dbo].[movies] ([title], [overview]) VALUES (N'The Golden Compass', N'After overhearing a shocking secret, precocious orphan Lyra Belacqua trades her carefree existence roaming the halls of Jordan College for an otherworldly adventure in the far North, unaware that its part of her destiny.')
GO
SET IDENTITY_INSERT [dbo].[movies2] ON 
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'Avatar', N'In the 22nd century, a paraplegic Marine is dispatched to the moon Pandora on a unique mission, but becomes torn between following orders and protecting an alien civilization.', N'Action, Adventure, Fantasy, Science Fiction', 1)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'Pirates of the Caribbean: At World''s End', N'Captain Barbossa, long believed to be dead, has come back to life and is headed to the edge of the Earth with Will Turner and Elizabeth Swann. But nothing is quite as it seems.', N'Adventure, Fantasy, Action', 2)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'Spectre', N'A cryptic message from Bond''s past sends him on a trail to uncover a sinister organization. While M battles political forces to keep the secret service alive, Bond peels back the layers of deceit to reveal the terrible truth behind SPECTRE.', N'Action, Adventure, Crime', 3)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'The Dark Knight Rises', N'Following the death of District Attorney Harvey Dent, Batman assumes responsibility for Dent''s crimes to protect the late attorney''s reputation and is subsequently hunted by the Gotham City Police Department. Eight years later, Batman encounters the mysterious Selina Kyle and the villainous Bane, a new terrorist leader who overwhelms Gotham''s finest. The Dark Knight resurfaces to protect a city that has branded him an enemy.', N'Action, Crime, Drama, Thriller', 4)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'John Carter', N'John Carter is a war-weary, former military captain who''s inexplicably transported to the mysterious and exotic planet of Barsoom (Mars) and reluctantly becomes embroiled in an epic conflict. It''s a world on the brink of collapse, and Carter rediscovers his humanity when he realizes the survival of Barsoom and its people rests in his hands.', N'Action, Adventure, Science Fiction', 5)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'Spider-Man 3', N'The seemingly invincible Spider-Man goes up against an all-new crop of villain – including the shape-shifting Sandman. While Spider-Man''s superpowers are altered by an alien organism, his alter ego, Peter Parker, deals with nemesis Eddie Brock and also gets caught up in a love triangle.', N'Fantasy, Action, Adventure', 6)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'Tangled', N'When the kingdom''s most wanted-and most charming-bandit Flynn Rider hides out in a mysterious tower, he''s taken hostage by Rapunzel, a beautiful and feisty tower-bound teen with 70 feet of magical, golden hair. Flynn''s curious captor, who''s looking for her ticket out of the tower where she''s been locked away for years, strikes a deal with the handsome thief and the unlikely duo sets off on an action-packed escapade, complete with a super-cop horse, an over-protective chameleon and a gruff gang of pub thugs.', N'Animation, Family', 7)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'Avengers: Age of Ultron', N'When Tony Stark tries to jumpstart a dormant peacekeeping program, things go awry and Earth''s Mightiest Heroes are put to the ultimate test as the fate of the planet hangs in the balance. As the villainous Ultron emerges, it is up to The Avengers to stop him from enacting his terrible plans, and soon uneasy alliances and unexpected action pave the way for an epic and unique global adventure.', N'Action, Adventure, Science Fiction', 8)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'Harry Potter and the Half-Blood Prince', N'As Harry begins his sixth year at Hogwarts, he discovers an old book marked as ''Property of the Half-Blood Prince'', and begins to learn more about Lord Voldemort''s dark past.', N'Adventure, Fantasy, Family', 9)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'Batman v Superman: Dawn of Justice', N'Fearing the actions of a god-like Super Hero left unchecked, Gotham City''s own formidable, forceful vigilante takes on Metropolis''s most revered, modern-day savior, while the world wrestles with what sort of hero it really needs. And with Batman and Superman at war with one another, a new threat quickly arises, putting mankind in greater danger than it''s ever known before.', N'Action, Adventure, Fantasy', 10)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'Superman Returns', N'Superman returns to discover his 5-year absence has allowed Lex Luthor to walk free, and that those he was closest too felt abandoned and have moved on. Luthor plots his ultimate revenge that could see millions killed and change the face of the planet forever, as well as ridding himself of the Man of Steel.', N'Adventure, Fantasy, Action, Science Fiction', 11)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'Quantum of Solace', N'Quantum of Solace continues the adventures of James Bond after Casino Royale. Betrayed by Vesper, the woman he loved, 007 fights the urge to make his latest mission personal. Pursuing his determination to uncover the truth, Bond and M interrogate Mr. White, who reveals that the organization that blackmailed Vesper is far more complex and dangerous than anyone had imagined.', N'Adventure, Action, Thriller, Crime', 12)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'Pirates of the Caribbean: Dead Man''s Chest', N'Captain Jack Sparrow works his way out of a blood debt with the ghostly Davey Jones, he also attempts to avoid eternal damnation.', N'Adventure, Fantasy, Action', 13)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'The Lone Ranger', N'The Texas Rangers chase down a gang of outlaws led by Butch Cavendish, but the gang ambushes the Rangers, seemingly killing them all. One survivor is found, however, by an American Indian named Tonto, who nurses him back to health. The Ranger, donning a mask and riding a white stallion named Silver, teams up with Tonto to bring the unscrupulous gang and others of that ilk to justice.', N'Action, Adventure, Western', 14)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'Man of Steel', N'A young boy learns that he has extraordinary powers and is not of this earth. As a young man, he journeys to discover where he came from and what he was sent here to do. But the hero in him must emerge if he is to save the world from annihilation and become the symbol of hope for all mankind.', N'Action, Adventure, Fantasy, Science Fiction', 15)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'The Chronicles of Narnia: Prince Caspian', N'One year after their incredible adventures in the Lion, the Witch and the Wardrobe, Peter, Edmund, Lucy and Susan Pevensie return to Narnia to aid a young prince whose life has been threatened by the evil King Miraz. Now, with the help of a colorful cast of new characters, including Trufflehunter the badger and Nikabrik the dwarf, the Pevensie clan embarks on an incredible quest to ensure that Narnia is returned to its rightful heir.', N'Adventure, Family, Fantasy', 16)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'The Avengers', N'When an unexpected enemy emerges and threatens global safety and security, Nick Fury, director of the international peacekeeping agency known as S.H.I.E.L.D., finds himself in need of a team to pull the world back from the brink of disaster. Spanning the globe, a daring recruitment effort begins!', N'Science Fiction, Action, Adventure', 17)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'Pirates of the Caribbean: On Stranger Tides', N'Captain Jack Sparrow crosses paths with a woman from his past, and he''s not sure if it''s love -- or if she''s a ruthless con artist who''s using him to find the fabled Fountain of Youth. When she forces him aboard the Queen Anne''s Revenge, the ship of the formidable pirate Blackbeard, Jack finds himself on an unexpected adventure in which he doesn''t know who to fear more: Blackbeard or the woman from his past.', N'Adventure, Action, Fantasy', 18)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'Men in Black 3', N'Agents J (Will Smith) and K (Tommy Lee Jones) are back...in time. J has seen some inexplicable things in his 15 years with the Men in Black, but nothing, not even aliens, perplexes him as much as his wry, reticent partner. But when K''s life and the fate of the planet are put at stake, Agent J will have to travel back in time to put things right. J discovers that there are secrets to the universe that K never told him - secrets that will reveal themselves as he teams up with the young Agent K (Josh Brolin) to save his partner, the agency, and the future of humankind.', N'Action, Comedy, Science Fiction', 19)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'The Hobbit: The Battle of the Five Armies', N'Immediately after the events of The Desolation of Smaug, Bilbo and the dwarves try to defend Erebor''s mountain of treasure from others who claim it: the men of the ruined Laketown and the elves of Mirkwood. Meanwhile an army of Orcs led by Azog the Defiler is marching on Erebor, fueled by the rise of the dark lord Sauron. Dwarves, elves and men must unite, and the hope for Middle-Earth falls into Bilbo''s hands.', N'Action, Adventure, Fantasy', 20)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'The Amazing Spider-Man', N'Peter Parker is an outcast high schooler abandoned by his parents as a boy, leaving him to be raised by his Uncle Ben and Aunt May. Like most teenagers, Peter is trying to figure out who he is and how he got to be the person he is today. As Peter discovers a mysterious briefcase that belonged to his father, he begins a quest to understand his parents'' disappearance – leading him directly to Oscorp and the lab of Dr. Curt Connors, his father''s former partner. As Spider-Man is set on a collision course with Connors'' alter ego, The Lizard, Peter will make life-altering choices to use his powers and shape his destiny to become a hero.', N'Action, Adventure, Fantasy', 21)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'Robin Hood', N'When soldier Robin happens upon the dying Robert of Loxley, he promises to return the man''s sword to his family in Nottingham. There, he assumes Robert''s identity romances his widow, Marion and draws the ire of the town''s sheriff and King John''s henchman, Godfrey.', N'Action, Adventure', 22)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'The Hobbit: The Desolation of Smaug', N'The Dwarves, Bilbo and Gandalf have successfully escaped the Misty Mountains, and Bilbo has gained the One Ring. They all continue their journey to get their gold back from the Dragon, Smaug.', N'Adventure, Fantasy', 23)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'The Golden Compass', N'After overhearing a shocking secret, precocious orphan Lyra Belacqua trades her carefree existence roaming the halls of Jordan College for an otherworldly adventure in the far North, unaware that it''s part of her destiny.', N'Adventure, Fantasy', 24)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'King Kong', N'In 1933 New York, an overly ambitious movie producer coerces his cast and hired ship crew to travel to mysterious Skull Island, where they encounter Kong, a giant ape who is immediately smitten with the leading lady.', N'Adventure, Drama, Action', 25)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'Titanic', N'84 years later, a 101-year-old woman named Rose DeWitt Bukater tells the story to her granddaughter Lizzy Calvert, Brock Lovett, Lewis Bodine, Bobby Buell and Anatoly Mikailavich on the Keldysh about her life set in April 10th 1912, on a ship called Titanic when young Rose boards the departing ship with the upper-class passengers and her mother, Ruth DeWitt Bukater, and her fiancé, Caledon Hockley. Meanwhile, a drifter and artist named Jack Dawson and his best friend Fabrizio De Rossi win third-class tickets to the ship in a game. And she explains the whole story from departure until the death of Titanic on its first and last voyage April 15th, 1912 at 2:20 in the morning.', N'Drama, Romance, Thriller', 26)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'Captain America: Civil War', N'Following the events of Age of Ultron, the collective governments of the world pass an act designed to regulate all superhuman activity. This polarizes opinion amongst the Avengers, causing two factions to side with Iron Man or Captain America, which causes an epic battle between former allies.', N'Adventure, Action, Science Fiction', 27)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'Battleship', N'When mankind beams a radio signal into space, a reply comes from ‘Planet G’, in the form of several alien crafts that splash down in the waters off Hawaii. Lieutenant Alex Hopper is a weapons officer assigned to the USS John Paul Jones, part of an international naval coalition which becomes the world''s last hope for survival as they engage the hostile alien force of unimaginable strength. While taking on the invaders, Hopper must also try to live up to the potential his brother, and his fiancée''s father, Admiral Shane, expect of him.', N'Thriller, Action, Adventure, Science Fiction', 28)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'Jurassic World', N'Twenty-two years after the events of Jurassic Park, Isla Nublar now features a fully functioning dinosaur theme park, Jurassic World, as originally envisioned by John Hammond.', N'Action, Adventure, Science Fiction, Thriller', 29)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'Skyfall', N'When Bond''s latest assignment goes gravely wrong and agents around the world are exposed, MI6 is attacked forcing M to relocate the agency. These events cause her authority and position to be challenged by Gareth Mallory, the new Chairman of the Intelligence and Security Committee. With MI6 now compromised from both inside and out, M is left with one ally she can trust: Bond. 007 takes to the shadows - aided only by field agent, Eve - following a trail to the mysterious Silva, whose lethal and hidden motives have yet to reveal themselves.', N'Action, Adventure, Thriller', 30)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'Spider-Man 2', N'Peter Parker is going through a major identity crisis. Burned out from being Spider-Man, he decides to shelve his superhero alter ego, which leaves the city suffering in the wake of carnage left by the evil Doc Ock. In the meantime, Parker still can''t act on his feelings for Mary Jane Watson, a girl he''s loved since childhood.', N'Action, Adventure, Fantasy', 31)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'Iron Man 3', N'When Tony Stark''s world is torn apart by a formidable terrorist called the Mandarin, he starts an odyssey of rebuilding and retribution.', N'Action, Adventure, Science Fiction', 32)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'Alice in Wonderland', N'Alice, an unpretentious and individual 19-year-old, is betrothed to a dunce of an English nobleman. At her engagement party, she escapes the crowd to consider whether to go through with the marriage and falls down a hole in the garden after spotting an unusual rabbit. Arriving in a strange and surreal place called ''Underland,'' she finds herself in a world that resembles the nightmares she had as a child, filled with talking animals, villainous queens and knights, and frumious bandersnatches. Alice realizes that she is there for a reason – to conquer the horrific Jabberwocky and restore the rightful queen to her throne.', N'Family, Fantasy, Adventure', 33)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'X-Men: The Last Stand', N'When a cure is found to treat mutations, lines are drawn amongst the X-Men and The Brotherhood, a band of powerful mutants organized under Xavier''s former ally, Magneto.', N'Adventure, Action, Science Fiction, Thriller', 34)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'Monsters University', N'A look at the relationship between Mike and Sulley during their days at Monsters University — when they weren''t necessarily the best of friends.', N'Animation, Family', 35)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'Transformers: Revenge of the Fallen', N'Sam Witwicky leaves the Autobots behind for a normal life. But when his mind is filled with cryptic symbols, the Decepticons target him and he is dragged back into the Transformers'' war.', N'Science Fiction, Action, Adventure', 36)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'Transformers: Age of Extinction', N'As humanity picks up the pieces, following the conclusion of "Transformers: Dark of the Moon," Autobots and Decepticons have all but vanished from the face of the planet. However, a group of powerful, ingenious businessman and scientists attempt to learn from past Transformer incursions and push the boundaries of technology beyond what they can control - all while an ancient, powerful Transformer menace sets Earth in his cross-hairs.', N'Science Fiction, Action, Adventure', 37)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'Oz: The Great and Powerful', N'Oscar Diggs, a small-time circus illusionist and con-artist, is whisked from Kansas to the Land of Oz where the inhabitants assume he''s the great wizard of prophecy, there to save Oz from the clutches of evil.', N'Fantasy, Adventure, Family', 38)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'The Amazing Spider-Man 2', N'For Peter Parker, life is busy. Between taking out the bad guys as Spider-Man and spending time with the person he loves, Gwen Stacy, high school graduation cannot come quickly enough. Peter has not forgotten about the promise he made to Gwen''s father to protect her by staying away, but that is a promise he cannot keep. Things will change for Peter when a new villain, Electro, emerges, an old friend, Harry Osborn, returns, and Peter uncovers new clues about his past.', N'Action, Adventure, Fantasy', 39)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'TRON: Legacy', N'Sam Flynn, the tech-savvy and daring son of Kevin Flynn, investigates his father''s disappearance and is pulled into The Grid. With the help of a mysterious program named Quorra, Sam quests to stop evil dictator Clu from crossing into the real world.', N'Adventure, Action, Science Fiction', 40)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'Cars 2', N'Star race car Lightning McQueen and his pal Mater head overseas to compete in the World Grand Prix race. But the road to the championship becomes rocky as Mater gets caught up in an intriguing adventure of his own: international espionage.', N'Animation, Family, Adventure, Comedy', 41)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'Green Lantern', N'For centuries, a small but powerful force of warriors called the Green Lantern Corps has sworn to keep intergalactic order. Each Green Lantern wears a ring that grants him superpowers. But when a new enemy called Parallax threatens to destroy the balance of power in the Universe, their fate and the fate of Earth lie in the hands of the first human ever recruited.', N'Adventure, Action, Thriller, Science Fiction', 42)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'Toy Story 3', N'Woody, Buzz, and the rest of Andy''s toys haven''t been played with in years. With Andy about to go to college, the gang find themselves accidentally left at a nefarious day care center. The toys must band together to escape and return home to Andy.', N'Animation, Family, Comedy', 43)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'Terminator Salvation', N'All grown up in post-apocalyptic 2018, John Connor must lead the resistance of humans against the increasingly dominating militaristic robots. But when Marcus Wright appears, his existence confuses the mission as Connor tries to determine whether Wright has come from the future or the past -- and whether he''s friend or foe.', N'Action, Science Fiction, Thriller', 44)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'Furious 7', N'Deckard Shaw seeks revenge against Dominic Toretto and his family for his comatose brother.', N'Action', 45)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'World War Z', N'Life for former United Nations investigator Gerry Lane and his family seems content. Suddenly, the world is plagued by a mysterious infection turning whole human populations into rampaging mindless zombies. After barely escaping the chaos, Lane is persuaded to go on a mission to investigate this disease. What follows is a perilous trek around the world where Lane must brave horrific dangers and long odds to find answers before human civilization falls.', N'Action, Drama, Horror, Science Fiction, Thriller', 46)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'X-Men: Days of Future Past', N'The ultimate X-Men ensemble fights a war for the survival of the species across two time periods as they join forces with their younger selves in an epic battle that must change the past – to save our future.', N'Action, Adventure, Fantasy, Science Fiction', 47)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'Star Trek Into Darkness', N'When the crew of the Enterprise is called back home, they find an unstoppable force of terror from within their own organization has detonated the fleet and everything it stands for, leaving our world in a state of crisis. With a personal score to settle, Captain Kirk leads a manhunt to a war-zone world to capture a one man weapon of mass destruction. As our heroes are propelled into an epic chess game of life and death, love will be challenged, friendships will be torn apart, and sacrifices must be made for the only family Kirk has left: his crew.', N'Action, Adventure, Science Fiction', 48)
GO
INSERT [dbo].[movies2] ([title], [overview], [genres], [objId]) VALUES (N'Jack the Giant Slayer', N'The story of an ancient war that is reignited when a young farmhand unwittingly opens a gateway between our world and a fearsome race of giants. Unleashed on the Earth for the first time in centuries, the giants strive to reclaim the land they once lost, forcing the young man, Jack into the battle of his life to stop them. Fighting for a kingdom, its people, and the love of a brave princess, he comes face to face with the unstoppable warriors he thought only existed in legend–and gets the chance to become a legend himself.', N'Action, Family, Fantasy', 49)
GO
SET IDENTITY_INSERT [dbo].[movies2] OFF
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (1, N'cat')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (2, N'banana')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (3, N'airplane')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (4, N'pipe')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (5, N'cloud')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (6, N'hammer')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (7, N'pencil')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (8, N'tiger')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (9, N'apple')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (10, N'carrot')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (11, N'rocket')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (12, N'spoon')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (13, N'giraffe')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (14, N'donut')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (15, N'helmet')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (16, N'lamp')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (17, N'octopus')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (18, N'pizza')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (19, N'umbrella')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (20, N'violin')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (21, N'zebra')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (22, N'balloon')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (23, N'cactus')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (24, N'dolphin')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (25, N'elephant')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (26, N'frog')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (27, N'guitar')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (28, N'hat')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (29, N'igloo')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (30, N'jacket')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (31, N'kangaroo')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (32, N'lemon')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (33, N'microscope')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (34, N'notebook')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (35, N'ostrich')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (36, N'panda')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (37, N'quill')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (38, N'rainbow')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (39, N'snake')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (40, N'telescope')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (41, N'unicorn')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (42, N'volcano')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (43, N'whale')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (44, N'xylophone')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (45, N'yogurt')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (46, N'zoo')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (47, N'bicycle')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (48, N'candle')
GO
INSERT [dbo].[objects] ([objId], [keyword]) VALUES (49, N'drum')
GO
