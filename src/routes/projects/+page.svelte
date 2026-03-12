<script lang="ts">
	type Project = {
		id: number;
		title: string;
		description: string[];
		tags: string[];
		date: string;
		expanded: boolean;
		image?: string;
	};

	let projects = $state<Project[]>([
		{
			id: 1,
			title: '[CHN]黄墙',
			description:[
		'去年夏天和朋友开车路过时，朋友评价道：这墙真阴间啊。',
		'我们很难把一堵墙称作“阴间”：城市夜晚的恐怖总是属于黑暗，无人问津的寂静；一种脱离了日间活动白噪的荒原，好像要随时随地从地上长出jumpscare一样。可这在建筑频谱上活跃而嘈杂的高歌，激昂地把路边的一切照亮。它只是让人恶心而已。我们不再是黑暗中的赤裸动物，在一天的疲惫之后小心翼翼地匿进巢穴；我们是不眠的存在，声光电编码的眩晕注入左眼球，刚闭上的眼皮被扒开，瞳孔快速缩小，checked，我们还活着。',
		'墙的颜色，顶部的瓦片和远处的建筑让人分不清自己活在什么年代。黄色是历史的暧昧：黄袍皇上，竹简纸黄，山水画空背景和金子。身着古装的女孩臭美，仿古建筑下人山人海。阴间是累积一切过去的地方。我们倾向于相信身边死去的人不会立刻消失，而是到了其他世界；可丧礼之后的无数日月里的梦总是与现实重叠，看什么像什么；我们才发现了轮回的谜。大概就是现在：瓦片的粗粝下并没有什么空间遮挡风雨，它仅仅是黄色的边界；杨黛玉们手中的镜子比任何皮肤都光滑，比任何表情都复杂，比任何器官都亲密：另一个不太一样的自己总在这里。而被围起的建筑不过是墙的脚注，仿古建筑作为其足下的考古遗迹的重现让这黄光和它的重影们熠熠生辉。它是从阴间醒来的现实-指涉。'
	],
			tags: ['Prose', 'Luoyang'],
			date: 'March 2024',
			image: '/wall.jpg',
			expanded: false
			
		},
		{
			id: 2,
			title: '[CHN]镂空立牌',
			description:['“洛阳以前也是阔过的...” “我不想听”我打断我爸，把烧牛肉夹到碗里。',
			'铁锈是城市脱胎换骨的羊水，一场代谢的痕迹。一旦人们开始疲于奔命，清晨的阳光便洒在铁锈上，但它并不耀眼，只是余出一层温热的红色。这层血痂在路旁并不突兀，因为分割着它皮肤的空白给不出任何作为景观的意义，生产单位的名字就是生产单位，就像铁锈就是铁的表面。无人在此驻足: 自此向西北绵延到城市边缘的一切就是这些文字。轻而易举的眼见为实让它显得单调和无聊；由其老旧给人的亲切没有多余的想象空间，铁锈还未像青铜一只脚踏入历史。无论城市先它一步还是它姗姗来迟，痂下的血肉永远不会在场。到了见不得光的夜里，入睡前陶醉于白日汗水的疲倦才偶尔看见铁的真相：褐色斑点之间的灰黑反射着路灯的光，被黑暗平铺在大地上与天空中的星丛对齐。失去感知之后，梦境之前的空白充斥着对恐怖的设想，那从未生锈的锋利，充满力量的金属光泽和棱角会分配切割这个城市的一切。','先锋队仅是群众的空能指，我总是做梦。'],	
			tags: ['Prose', 'Luoyang'],
			date: 'February 2024',
			image: '/cut.jpg',
			expanded: false
		},
		{
			id: 3,
			title: '[ENG-CHN]Barbara Johnson, They Urn It',
			description:
				['They make money the old-fashioned way: they earn it.',
					'—ActorJohn Houseman for Smith Barney',
					'I',
					'What is a thing? “A jug is a thing,” writes the philosopher Martin Heidegger in an essay called “The Thing,” and “a pair of peasant shoes,” in an essay called “The Origin ofthe Work ofArt.”',
					'Looking at the titles of Heidegger’s two essays, one is struck by the juxta¬ position of things and art. A truly thingly thing—as one says a “manly man”—should not be so close to art, we think. A mere thing is nothing like a well-wrought urn, we insist. On the other hand, where but in art do we re¬ ally encounter the materiality of daily life? Where but in Chardin’s paintings do we taste the peach skins, touch the cards, pluck the chicken? And even in Jackson Pollock’s paintings or other works of non-representational art, don’t we feel the nervousness of the painter, the texture of the paint, the pull of gravity? Perhaps, after all, it takes art to bring out the thingliness ofthings.',
					'Or philosophy. The first problem to solve is why Heidegger refers to the “made things” that surround us, not to the “found things,” the “thingly things,” that they—and we—are made of. This is because, he writes, our traditional ways of approaching the thingness of the thing as a subject with its predicate, as a manifold of sensations, as matter in a particular form—are fallacious ways of getting nearer to it. The moment we begin to talk about things at all, indeed, we find the structure of Latin grammar in¬ adequately translating the Greek sense of being:',
					'According to current opinion, this definition of the thingness ofthe thing as the substance with its accidents seems to correspond to our natural outlook on things. No wonder that the current attitude toward things—our way of addressing ourselves to things and speaking about them—has adapted itself to this common view of the thing. A simple propositional statement consists ofthe subject, which is the Latin translation, hence already a reinterpretation, of hupokeimenon and the predicate, in which the things traits are stated ofit. Who would have the temerity to assail these simple fundamental relations be¬ tween thing and statement, between sentence structure and thing-structure? Nevertheless we must ask: is the structure of a simple propositional statement (the combination ofsubject and predicate) the mirror-image of the structure of the thing (of the union of substance with accidents)? Or could it be that even the structure of the thing as thus envisaged is a projection ofthe frame¬ work ofthe sentence?',
					'Trying to think about things, one becomes enmeshed in the usual illusory insolubilities, and one often unthinkingly reflects the religious notion that in the beginning, God created made things, formed matter. And that pesky syntax',
					'...',
	],
			tags: ['Translation', 'Deconstruction'],
			date: 'December 2023',
			expanded: false
		},
	]);

	let projectCount = $derived(projects.length);

	function toggleProject(id: number) {
		projects = projects.map((project) =>
			project.id === id ? { ...project, expanded: !project.expanded } : project
		);
	}
</script>

<h1>Writing/Translation Works</h1>
<p class="subtitle">{projectCount} Posts so far. Some prose, essay and Translations</p>

<div class="projects-grid">
	{#each projects as project (project.id)}
		<article class="project-card" aria-labelledby={`project-title-${project.id}`}>
			<div class="card-header">
				<h2 id={`project-title-${project.id}`}>{project.title}</h2>
				<span class="date">{project.date}</span>
			</div>

			<div class="tags" aria-label="Project tags">
				{#each project.tags as tag (`${project.id}-${tag}`)}
					<span class="tag">{tag}</span>
				{/each}
			</div>

{#if project.expanded}
	<div id={`project-description-${project.id}`} class="expanded-content">
		{#each project.description as paragraph, i (`${project.id}-${i}`)}
			<p class="description">{paragraph}</p>
		{/each}

		{#if project.image}
			<img
				class="project-image"
				src={project.image}
				alt={project.title}
			/>
		{/if}
	</div>
{/if}
			<button
				class="toggle-btn"
				type="button"
				onclick={() => toggleProject(project.id)}
				aria-expanded={project.expanded}
				aria-controls={`project-description-${project.id}`}
			>
				{project.expanded ? 'Show Less' : 'Show More'}
			</button>
		</article>
	{/each}
</div>

<style>
	h1 {
		margin-bottom: 0.25rem;
	}

	.subtitle {
		color: #666;
		margin-bottom: 2rem;
	}

	.projects-grid {
		display: flex;
		flex-direction: column;
		gap: 1.25rem;
	}

	.project-card {
		background: white;
		border: 1px solid #ddd;
		border-radius: 8px;
		padding: 1.5rem;
		transition: box-shadow 0.2s;
	}

	.project-card:hover {
		box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
	}

	.card-header {
		display: flex;
		justify-content: space-between;
		align-items: flex-start;
		gap: 1rem;
		margin-bottom: 0.75rem;
	}

	.card-header h2 {
		margin: 0;
		font-size: 1.25rem;
	}

	.date {
		color: #888;
		font-size: 0.85rem;
		white-space: nowrap;
	}

	.tags {
		display: flex;
		flex-wrap: wrap;
		gap: 0.4rem;
		margin-bottom: 0.75rem;
	}

	.tag {
		background: #f0e8e0;
		color: #6b4c3b;
		padding: 0.2rem 0.65rem;
		border-radius: 12px;
		font-size: 0.8rem;
	}

	.description {
		color: #444;
		line-height: 1.6;
		margin-bottom: 0.75rem;
		padding-top: 0.75rem;
		border-top: 1px solid #eee;
	}

	.toggle-btn {
		background: none;
		border: 1px solid #ccc;
		color: #555;
		padding: 0.45rem 0.9rem;
		border-radius: 6px;
		cursor: pointer;
		font-size: 0.9rem;
		font-family: inherit;
	}

	.toggle-btn:hover {
		border-color: #8b0000;
		color: #8b0000;
	}

	@media (max-width: 640px) {
		.card-header {
			flex-direction: column;
		}
	}
	.expanded-content {
	padding-top: 0.75rem;
	border-top: 1px solid #eee;
	margin-bottom: 0.75rem;
}

	.description {
	color: #444;
	line-height: 1.6;
	margin-bottom: 0.75rem;
}

	.project-image {
	width: 100%;
	max-width: 320px;
	height: auto;
	border-radius: 8px;
	display: block;
	margin-top: 0.5rem;
}
.description {
	color: #444;
	line-height: 1.6;
	margin: 0 0 0.75rem 0;
}
</style>