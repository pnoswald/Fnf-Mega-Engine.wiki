to add custom characters copy your custom character (assets\shared\images\characters) so i will use voldemar form the countryhumans mod
and after you do that go to Character.HX
and if you lazy copy and paste this
			case 'dad':
				// DAD ANIMATION LOADING CODE
				tex = Paths.getSparrowAtlas('characters/DADDY_DEAREST','shared',true);
				frames = tex;
				animation.addByPrefix('idle', 'Dad idle dance', 24);
				animation.addByPrefix('singUP', 'Dad Sing Note UP', 24);
				animation.addByPrefix('singRIGHT', 'Dad Sing Note RIGHT', 24);
				animation.addByPrefix('singDOWN', 'Dad Sing Note DOWN', 24);
				animation.addByPrefix('singLEFT', 'Dad Sing Note LEFT', 24);

				addOffset('idle');
				addOffset("singUP", -6, 50);
				addOffset("singRIGHT", 0, 27);
				addOffset("singLEFT", -10, 10);
				addOffset("singDOWN", 0, -30);

				playAnim('idle');
and change it to this
			case 'char':
				// VOLDEMARDARK ANIMATION LOADING CODE
				tex = Paths.getSparrowAtlas('characters/your_char','shared',true);
				frames = tex;
				animation.addByPrefix('idle', 'char idle dance', 24);
				animation.addByPrefix('singUP', 'char Sing Note UP', 24);
				animation.addByPrefix('singRIGHT', 'char Sing Note RIGHT', 24);
				animation.addByPrefix('singDOWN', 'char Sing Note DOWN', 24);
				animation.addByPrefix('singLEFT', 'char Sing Note LEFT', 24);

				addOffset('idle');
				addOffset("singUP", -6, 50);
				addOffset("singRIGHT", 0, 27);
				addOffset("singLEFT", -10, 10);
				addOffset("singDOWN", 0, -30);

				playAnim('idle');
if you want to add hell bob
do this
			case 'hellbob':
				if (FlxG.save.data.happybob)
				{
					tex = Paths.getSparrowAtlas('bob/happy/hellbob_assets');
				}
				else
				{
					tex = Paths.getSparrowAtlas('bob/hellbob_assets');
				}
				frames = tex;
				animation.addByPrefix('idle', "bobismad", 24);
				animation.addByPrefix('singUP', 'lol', 24, false);
				animation.addByPrefix('singDOWN', 'lol', 24, false);
				animation.addByPrefix('singUPmiss', 'lol', 24);
				animation.addByPrefix('singDOWNmiss', 'lol', 24);

				//addOffset('idle', 0, 27);

				playAnim('idle');

				flipX = true;