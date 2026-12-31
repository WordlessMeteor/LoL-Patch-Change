该存储库存储了CommunityDragon和DataDragon数据库中的**中文和英文**的关键json数据资源。主要包括以下文件夹下的数据资源：\
This repository stores **Chinese and English** key data resources in json format in CommunityDragon and DataDragon databases for patch change. It contains data resource files under the following folders:
1. https://raw.communitydragon.org/latest/
2. https://raw.communitydragon.org/latest/cdragon/arena/
3. https://raw.communitydragon.org/latest/cdragon/tft/
4. https://raw.communitydragon.org/latest/plugins/rcp-be-lol-game-data/global/default/v1/champions/
5. https://raw.communitydragon.org/latest/plugins/rcp-be-lol-game-data/global/default/v1/map-assets/
6. https://raw.communitydragon.org/latest/plugins/rcp-be-lol-game-data/global/default/v1/
7. https://raw.communitydragon.org/latest/plugins/rcp-be-lol-game-data/global/zh_cn/v1/champions/
8. https://raw.communitydragon.org/latest/plugins/rcp-be-lol-game-data/global/zh_cn/v1/map-assets/
9. https://raw.communitydragon.org/latest/plugins/rcp-be-lol-game-data/global/zh_cn/v1/
10. https://raw.communitydragon.org/pbe/
11. https://raw.communitydragon.org/pbe/cdragon/arena/
12. https://raw.communitydragon.org/pbe/cdragon/tft/
13. https://raw.communitydragon.org/pbe/plugins/rcp-be-lol-game-data/global/default/v1/champions/
14. https://raw.communitydragon.org/pbe/plugins/rcp-be-lol-game-data/global/default/v1/map-assets/
15. https://raw.communitydragon.org/pbe/plugins/rcp-be-lol-game-data/global/default/v1/
16. https://raw.communitydragon.org/pbe/plugins/rcp-be-lol-game-data/global/zh_cn/v1/champions/
17. https://raw.communitydragon.org/pbe/plugins/rcp-be-lol-game-data/global/zh_cn/v1/map-assets/
18. https://raw.communitydragon.org/pbe/plugins/rcp-be-lol-game-data/global/zh_cn/v1/
19. https://ddragon.leagueoflegends.com/cdn/15.23.1/data/en_US/
20. https://ddragon.leagueoflegends.com/cdn/15.23.1/data/zh_CN/

如果要查看完整的版本变更，请将[英雄联盟游戏数据变更存储库](https://github.com/WordlessMeteor/LoL-Dragon-Change-S16)克隆到本地，并查看标题为“离线数据资源更新”的提交。该存储库需要占用大约30 GB的本地空间。对于包含较多数据资源的更新的提交，本地加载仍然需要几分钟时间，请耐心等待。\
For complete patch change, please clone [LoL-Dragon-Change repository](https://github.com/WordlessMeteor/LoL-Dragon-Change-S16) to local and check the commit with header "Offline Data Resource Update". This repository takes up nearly 30 GiB disk space. For those commits that involve many data resources, it takes several minutes to load the diff locally, so you'd better wait.\
本存储库仅供查看更新内容。所有有效的日志文件都会保留。在每次测试服开启新赛季时，过往赛季的日志文件会从存储库中删除，并打包存放在[“日志存档”发行版](https://github.com/WordlessMeteor/LoL-Patch-Change/releases/tag/v0.0.0-log)中。\
This repository is only for diff checking use. All valid logs are reserved. Once new season is launched on PBE, the log files of the previous season will be removed from the repository and archived into the [Log archive release](https://github.com/WordlessMeteor/LoL-Patch-Change/releases/tag/v0.0.0-log).

----
# 日志说明（Log Explanation）
<table>
	<thead>
		<tr>
			<th style="text-align:center;">文件名<br>Filename</th>
			<th style="text-align:center;">更新模式代号<br>Updating Mode No.</th>
			<th style="text-align:center;">备注<br>Note</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td style="text-align:center;">2026-12-31 16-16-12</td>
			<td style="text-align:center;">1/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Live: Within-patch change</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-12-30 09-48-21</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Live: Within-patch change</li>
						<li>PBE: Within-patch change</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-12-26 17-08-44</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-12-22 17-29-10</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-12-21 10-48-48</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-12-19 12-41-24</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 17.1.848.9333 -> 17.1.849.3427</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-12-18 11-30-58</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 17.1.848.8180 -> 17.1.848.9333</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-12-17 11-51-15</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: Within-patch change</li>
						<li>PBE: 17.1.848.3856 -> 17.1.848.8180</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-12-16 09-07-20</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 17.1.847.9848 -> 17.1.848.3856</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-12-15 10-56-10</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 17.1.847.4928 -> 17.1.847.9848</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-12-14 10-37-58</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-12-13 09-50-25</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-12-12 10-23-25</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 17.1.847.0040 -> 17.1.847.4928</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-12-11 10-02-59</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.24.845.1217 -> 16.24.846.9498 (No changes)</li>
						<li>PBE: 17.1.846.5341 -> 17.1.847.0040</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-12-10 10-19-42</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.23.841.8428 -> 16.24.845.1217</li>
						<li>PBE: 17.1.846.0050 -> 17.1.846.5341</li>
					</ul>
				DDragon: 16.23.1 -> 16.24.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-12-09 07-06-04</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.24.844.7084 -> 17.1.846.0050</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-12-08 19-31-54</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-12-07 15-40-48</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-12-06 21-06-59</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-12-05 08-13-58</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.24.844.1371 -> 16.24.844.7084 (No changes)</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-12-04 07-06-53</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.24.844.0205 -> 16.24.844.1371 (No changes)</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-12-03 07-58-30</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.24.843.5017 -> 16.24.844.0205</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-12-02 14-48-34</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.24.842.7975 -> 16.24.843.5017</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-12-01 14-04-59</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: Within-patch change</li>
						<li>PBE: 16.24.842.0984 -> 16.24.842.7975</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-11-30 13-14-23</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-11-29 15-18-51</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-11-28 14-12-16</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-11-27 09-14-49</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-11-26 15-49-16</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.24.841.6789 -> 16.24.842.0984</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-11-25 18-48-54</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.23.841.3489 -> 16.23.841.8428 (No changes)</li>
						<li>PBE: 16.24.841.2701 -> 16.24.841.6789</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-11-24 20-17-27</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.23.840.6595 -> 16.23.841.3489</li>
						<li>PBE: 16.24.840.7700 -> 16.24.841.2701</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-11-22 10-54-06</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-11-21 11-39-12</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.23.840.5218 -> 16.23.840.6595 (No changes)</li>
						<li>PBE: 16.24.840.3318 -> 16.24.840.7700</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-11-20 12-56-12</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.23.839.9929 -> 16.23.840.5218</li>
						<li>PBE: 16.24.839.8832 -> 16.24.840.3318</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-11-19 09-50-45</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.22.834.8910 -> 16.23.839.9929</li>
						<li>PBE: 16.24.839.4663 -> 16.24.839.8832</li>
					</ul>
				DDragon: 16.22.1 -> 16.23.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-11-18 07-31-13</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.23.838.4656 -> 16.24.839.4663</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-11-17 09-27-50</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-11-15 22-44-54</td>
			<td style="text-align:center;">1/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.23.837.9578 -> 16.23.838.4656 (No changes)</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-11-12 12-14-53</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.23.837.3184 -> 16.23.837.7539</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-11-11 07-34-38</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.23.836.8918 -> 16.23.837.3184</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-11-10 08-20-42</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.23.836.4504 -> 16.23.836.8918</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-11-07 11-28-29</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.23.835.9444 -> 16.23.836.4504</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-11-06 07-39-29</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.23.835.5229 -> 16.23.835.9444</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-11-05 08-15-45</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.21.834.2754 -> 16.22.834.8910</li>
						<li>PBE: 16.23.835.0685 -> 16.23.835.5229</li>
					</ul>
				DDragon: 16.21.1 -> 16.22.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-11-04 08-03-21</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.22.834.0287 -> 16.23.835.0685</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-11-03 15-21-59</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-11-02 10-36-54</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-11-01 09-11-33</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.21.832.8265 -> 16.21.834.2754 (No changes)</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-10-31 08-25-21</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.21.829.8620 -> 16.21.832.8265</li>
						<li>PBE: 16.22.833.4968 -> 16.22.834.0287</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-10-30 14-49-06</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.22.833.1392 -> 16.22.833.4968</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-10-29 05-51-00</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.22.832.6211 -> 16.22.833.1392</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-10-28 05-18-03</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.22.832.1601 -> 16.22.832.6211</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-10-27 06-10-24</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.22.831.6254 -> 16.22.832.1601</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-10-26 15-27-00</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-10-25 19-22-43</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-10-24 11-22-51</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.22.831.2239 -> 16.22.831.6254</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-10-23 16-17-23</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.22.830.6571 -> 16.22.831.2239</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-10-22 14-56-21</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.20.824.8524 -> 16.21.829.8620</li>
						<li>PBE: 16.22.830.1522 -> 16.22.830.6571</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-10-21 06-09-42</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.21.828.9811 -> 16.22.830.1522</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-10-20 15-49-39</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-10-19 12-47-34</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-10-17 10-57-23</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.21.828.4168 -> 16.21.828.9811</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-10-16 05-23-56</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.21.828.2428 -> 16.21.828.4168</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-10-15 05-18-16</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.21.827.7638 -> 16.21.828.2428</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-10-14 06-12-08</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.21.827.3771 -> 16.21.827.7638</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-10-13 12-15-17</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.21.826.8295 -> 16.21.827.3771</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-10-12 03-15-03</td>
			<td style="text-align:center;">1/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-10-11 12-36-50</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.21.826.4391 -> 16.21.826.8295</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-10-09 11-56-52</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.21.826.0843 -> 16.21.826.4391</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-10-08 13-10-03</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.21.825.5794 -> 16.21.826.0843</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-10-08 05-33-08</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: Within-patch change</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-10-07 22-44-19</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.19.823.0722 -> 16.20.824.8524</li>
						<li>PBE: 16.20.824.5011 -> 16.21.825.5794</li>
					</ul>
				DDragon: 16.19.1 -> 16.20.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-10-03 19-09-51</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.20.823.9364 -> 16.20.824.5011</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-10-02 20-34-15</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.20.823.7719 -> 16.20.823.9364</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-10-01 18-19-52</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.20.823.2780 -> 16.20.823.7719</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-09-30 10-09-40</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.19.821.7343 -> 16.19.823.0722</li>
						<li>PBE: 16.20.822.8977 -> 16.20.823.2780</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-09-29 08-39-03</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.20.822.4341 -> 16.20.822.8977</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-09-28 08-27-34</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-09-27 12-36-39</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: Within-patch change</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-09-26 11-21-59</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: Within-patch change</li>
						<li>PBE: 16.20.822.0103 -> 16.20.822.4341</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-09-25 11-05-26</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.20.821.4880 -> 16.20.822.0103</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-09-24 09-25-56</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.19.820.7193 -> 16.19.821.7343 (No changes)</li>
						<li>PBE: 16.20.820.9878 -> 16.20.821.4880</li>
					</ul>
				DDragon: 16.18.1 -> 16.19.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-09-23 16-24-37</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.18.817.5716 -> 16.19.820.7193</li>
						<li>PBE: 16.19.819.8988 -> 16.20.820.9878</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-09-20 14-36-57</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-09-19 09-29-56</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.19.819.2364 -> 16.19.819.8988</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-09-18 13-27-32</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.19.818.9424 -> 16.19.819.2364</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-09-17 12-30-19</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.19.818.3952 -> 16.19.818.9424</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-09-16 09-02-07</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.19.817.8499 -> 16.19.818.3952</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-09-15 13-21-55</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.19.817.3481 -> 16.19.817.8499</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-09-14 16-12-18</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-09-13 16-56-58</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-09-12 11-57-50</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.18.816.5012 -> 16.18.817.5716 (No changes)</li>
						<li>PBE: 16.19.816.8182 -> 16.19.817.3481</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-09-11 11-11-59</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.17.810.4348 -> 16.18.816.5012</li>
						<li>PBE: 16.19.816.3976 -> 16.19.816.8182</li>
					</ul>
				DDragon: 16.17.1 -> 16.18.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-09-10 09-53-53</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.18.814.7109 -> 16.19.816.3976</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-09-09 07-43-23</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-09-07 17-04-03</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-09-06 13-35-22</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-09-05 12-39-36</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.18.814.2293 -> 16.18.814.7109</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-09-04 10-29-38</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.18.813.9362 -> 16.18.814.2293</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-09-03 10-18-36</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.18.813.3107 -> 16.18.813.9362</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-09-02 10-07-17</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.18.812.9395 -> 16.18.813.3107</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-09-01 16-49-44</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.18.812.2924 -> 16.18.812.9395</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-08-31 11-59-55</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-08-30 10-55-23</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: Within-patch change</li>
						<li>PBE: Within-patch change</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-08-29 06-23-40</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.18.811.7674 -> 16.18.812.2924</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-08-28 06-19-38</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.18.811.1901 -> 16.18.811.7674</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-08-27 09-49-23</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.16.804.9184 -> 16.17.810.4348</li>
						<li>PBE: 16.18.810.7250 -> 16.18.811.1901</li>
					</ul>
				DDragon: 16.16.1 -> 16.17.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-08-26 06-16-45</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.17.809.9312 -> 16.18.810.7250</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-08-25 06-04-47</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.17.809.4351 -> 16.17.809.9312 (No changes)</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-08-22 07-18-11</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.17.808.7655 -> 16.17.809.4351</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-08-21 05-14-07</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.17.808.5025 -> 16.17.808.7655</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-08-20 06-35-31</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.17.807.9522 -> 16.17.808.5025</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-08-19 05-14-28</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.17.807.4128 -> 16.17.807.9522</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-08-18 05-31-58</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.17.806.8374 -> 16.17.807.4128</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-08-16 16-22-26</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: Within-patch change</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-08-15 15-10-09<br>2026-08-16 01-34-04</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.17.806.2962 -> 16.17.806.8374</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-08-14 05-48-48</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.17.805.7408 -> 16.17.806.2962</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-08-13 18-53-58</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.15.802.4387 -> 16.16.804.9184</li>
						<li>PBE: 16.17.805.3919 -> 16.17.805.7408</li>
					</ul>
				DDragon: 16.15.1 -> 16.16.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-08-12 11-36-07</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.16.804.2073 -> 16.17.805.3919</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-08-11 12-49-44</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-08-10 13-25-00</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-08-09 16-20-05</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-08-08 14-00-17</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.16.803.4355 -> 16.16.804.2073</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-08-07 14-00-23</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.16.803.1273 -> 16.16.803.4355</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-08-06 07-20-58</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.16.802.5796 -> 16.16.803.1273</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-08-05 07-27-36</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.15.801.3452 -> 16.15.802.4387 (No changes)</li>
						<li>PBE: 16.16.802.1054 -> 16.16.802.5796</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-08-04 11-40-59</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: Within-patch change</li>
						<li>PBE: 16.16.801.6381 -> 16.16.802.1054</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-08-03 11-50-39</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-08-02 14-58-28</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-08-01 08-26-45</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.15.800.8073 -> 16.15.801.3452</li>
						<li>PBE: 16.16.801.1843 -> 16.16.801.6381</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-07-31 06-04-38</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.15.799.6036 -> 16.15.800.8073</li>
						<li>PBE: 16.16.800.5346 -> 16.16.801.1843</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-07-30 06-58-36</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.14.794.9266 -> 16.15.799.6036</li>
						<li>PBE: 16.16.800.0032 -> 16.16.800.5346</li>
					</ul>
				DDragon: 16.14.1 -> 16.15.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-07-29 05-56-23</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.15.799.1534 -> 16.16.800.0032</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-07-28 10-23-43</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: Within-patch change</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-07-27 07-17-57</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.15.798.8153 -> 16.15.799.1534</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-07-25 05-25-48</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.15.798.3527 -> 16.15.798.8153</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-07-24 05-30-46</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.16.798.3286 -> 16.15.798.3527</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-07-23 10-24-34</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.14.794.5912 -> 16.14.794.9266 (No changes)</li>
						<li>PBE: 16.15.798.0841 -> 16.16.798.3286 (No changes)</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-07-23 05-22-47</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.15.797.5656 -> 16.15.798.0841</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-07-22 10-11-56</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.15.797.0408 -> 16.15.797.5656</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-07-21 06-05-23</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.15.796.5592 -> 16.15.797.0408</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-07-19 10-15-21</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: Within-patch change</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-07-18 06-15-16</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.15.796.1693 -> 16.15.796.5592</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-07-18 00-50-19</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: Within-patch change</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-07-17 18-36-25</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: Within-patch change</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-07-17 05-14-22</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.15.795.7415 -> 16.15.796.1693</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-07-16 05-36-33</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.13.791.5903 -> 16.14.794.5912</li>
						<li>PBE: 16.15.795.4193 -> 16.15.795.7415</li>
					</ul>
				DDragon: 16.13.1 -> 16.14.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-07-15 07-20-23</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: Within-patch change</li>
						<li>PBE: 16.14.794.2794 -> 16.15.795.4193</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-07-15 00-03-19</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-07-11 06-42-00</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.14.793.7810 -> 16.14.794.2794 (No changes)</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-07-10 05-06-34</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.14.793.5050 -> 16.14.793.7810</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-07-09 06-19-08</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.14.793.0471 -> 16.14.793.5050</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-07-08 14-42-17</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.14.792.6646 -> 16.14.793.0471</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-07-07 05-10-14</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.14.791.9415 -> 16.14.792.6646</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-07-06 15-07-51</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-07-03 15-45-21</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-07-01 09-41-22</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-06-30 10-20-48</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-06-29 13-59-44</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-06-28 14-18-33</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-06-27 13-21-09</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.13.790.6961 -> 16.13.791.5903</li>
						<li>PBE: 16.14.791.3133 -> 16.14.791.9415</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-06-26 12-29-38</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.14.790.8746 -> 16.14.791.3133</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-06-25 14-20-05</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.12.788.4269 -> 16.13.790.6961</li>
						<li>PBE: 16.14.790.5826 -> 16.14.790.8746</li>
					</ul>
				DDragon: 16.12.1 -> 16.13.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-06-24 12-56-34</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.13.789.3741 -> 16.14.790.5826</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-06-23 09-00-45</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-06-22 12-30-48</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-06-21 14-25-17</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-06-20 14-14-36</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.13.788.8140 -> 16.13.789.3741</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-06-19 13-38-18</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.13.788.6784 -> 16.13.788.8140</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-06-18 11-43-38</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.13.788.4874 -> 16.13.788.6784</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-06-17 12-55-31</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.12.786.9679 -> 16.12.788.4269</li>
						<li>PBE: 16.13.787.7363 -> 16.13.788.4874</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-06-16 08-52-36</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: Within-patch change</li>
						<li>PBE: 16.13.787.2337 -> 16.13.787.7363</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-06-15 12-11-53</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-06-14 11-05-58</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-06-13 11-58-42</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.13.786.9776 -> 16.13.787.2337</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-06-12 11-47-58</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.12.785.1316 -> 16.12.786.9679</li>
						<li>PBE: 16.13.786.2007 -> 16.13.786.9776</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-06-11 12-19-20</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.11.782.9736 -> 16.12.785.1316</li>
						<li>PBE: 16.13.785.5142 -> 16.13.786.2007</li>
					</ul>
				DDragon: 16.11.1 -> 16.12.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-06-10 12-55-50</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.12.784.1696 -> 16.13.785.5142</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-06-09 08-55-22</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-06-08 11-12-50</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-06-07 12-39-20</td>
			<td style="text-align:center;">1/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-06-06 16-07-15</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.12.783.7340 -> 16.12.784.1696</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-06-05 09-08-59</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.12.783.3479 -> 16.12.783.7340</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-06-04 12-29-06</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.12.783.0944 -> 16.12.783.3479</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-06-03 12-53-43</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.11.782.1492 -> 16.11.782.9736</li>
						<li>PBE: 16.12.782.3334 -> 16.12.783.0944</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-06-02 12-39-33</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.11.781.1789 -> 16.11.782.1492</li>
						<li>PBE: 16.12.781.8833 -> 16.12.782.3334</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-06-01 11-45-53</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-05-31 13-00-44</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-05-30 13-12-06</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.12.781.3383 -> 16.12.781.8833</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-05-14 13-02-55</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.10.776.5552 -> 16.11.781.1789</li>
						<li>PBE: 16.12.780.7756 -> 16.12.781.3383</li>
					</ul>
				DDragon: 16.10.1 -> 16.11.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-05-28 05-01-30</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.11.779.4239 -> 16.12.780.7756</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-05-27 13-29-56</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-05-26 09-22-52</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-05-25 13-23-55</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-05-23 14-37-00</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.11.778.8377 -> 16.11.779.4239</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-05-22 13-01-20</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.11.778.5357 -> 16.11.778.8377</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-05-21 10-54-47</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.11.778.1368 -> 16.11.778.5357</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-05-20 12-34-01</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.11.777.7577 -> 16.11.778.1368</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-05-19 09-49-28</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.11.777.1127 -> 16.11.777.7577</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-05-18 12-42-24</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-05-16 10-53-26</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.11.776.7845 -> 16.11.777.1127</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-05-15 11-57-17</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.10.775.1511 -> 16.10.776.5552</li>
						<li>PBE: 16.11.776.2533 -> 16.11.776.7845</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-05-14 13-02-55</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.9.772.8292 -> 16.10.775.1511</li>
						<li>PBE: 16.11.775.8155 -> 16.11.776.2533</li>
					</ul>
				DDragon: 16.9.1 -> 16.10.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-05-13 11-59-27</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.10.774.9553 -> 16.11.775.8155</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-05-12 09-01-49</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-05-11 14-35-42</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: Within-patch change</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-05-11 12-56-05</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-05-10 13-23-24</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-05-09 12-52-23</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.10.774.2490 -> 16.10.774.9553</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-05-08 11-27-20</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.10.774.0673 -> 16.10.774.2490</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-05-07 13-36-24</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: Within-patch change</li>
						<li>PBE: 16.10.773.6911 -> 16.10.774.0673</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-05-06 13-43-16</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.10.773.3261 -> 16.10.773.6911</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-05-05 13-26-26</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.9.772.1032 -> 16.9.772.8292</li>
						<li>PBE: 16.10.772.7381 -> 16.10.773.3261</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-05-03 14-26-32</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-05-02 13-53-23</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.10.772.2761 -> 16.10.772.7381</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-05-01 13-35-41</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.9.771.8383 -> 16.9.772.1032 (No changes)</li>
						<li>PBE: 16.10.771.7210 -> 16.10.772.2761</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-04-30 12-11-27</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.8.766.8562 -> 16.9.771.8383</li>
						<li>PBE: 16.10.771.1448 -> 16.10.771.7210</li>
					</ul>
				DDragon: 16.8.1 -> 16.9.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-04-29 10-17-42</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.9.769.5709 -> 16.10.771.1448</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-04-28 12-14-12</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-04-27 12-32-27</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-04-26 12-46-17</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-04-25 11-58-11</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.9.769.0805 -> 16.9.769.5709</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-04-24 11-09-10</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.9.768.8025 -> 16.9.769.0805</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-04-23 11-36-09</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.9.768.2210 -> 16.9.768.8025</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-04-22 11-24-48</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: Within-patch change</li>
						<li>PBE: 16.9.767.7191 -> 16.9.768.2210</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-04-21 08-41-01</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.8.764.3737 -> 16.8.766.8562</li>
						<li>PBE: 16.9.767.2748 -> 16.9.767.7191</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-04-20 12-39-38</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-04-19 12-06-15</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-04-18 11-31-08</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.9.766.4840 -> 16.9.767.2748</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-04-17 11-21-40</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: Within-patch change</li>
						<li>PBE: 16.9.765.9681 -> 16.9.766.4840</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-04-16 05-29-17</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: Within-patch change</li>
						<li>PBE: 16.9.765.7322 -> 16.9.765.9681</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-04-15 16-58-10</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.7.760.9485 -> 16.8.764.3737</li>
						<li>PBE: 16.9.765.5176 -> 16.9.765.7322</li>
					</ul>
				DDragon: 16.7.1 -> 16.8.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-04-15 05-12-53</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.8.763.8450 -> 16.9.765.5176</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-04-14 16-28-26</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-04-13 19-14-30</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-04-12 14-53-57</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-04-11 13-26-02</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.8.763.7231 -> 16.8.763.8450 (No changes)</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-04-10 12-57-08</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.8.763.0776 -> 16.8.763.7231</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-04-09 13-53-59</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.8.762.5082 -> 16.8.763.0776</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-04-08 12-50-55</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.8.761.9394 -> 16.8.762.5082</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-04-07 10-17-58</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.8.761.5934 -> 16.8.761.9394</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-04-06 12-24-42</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-04-05 14-30-12</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.8.761.3427 -> 16.8.761.5934</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-04-04 06-11-42</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.8.760.8699 -> 16.8.761.3427</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-04-03 12-48-45</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.7.758.4427 -> 16.7.760.9485</li>
						<li>PBE: 16.8.760.3214 -> 16.8.760.8699</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-04-02 05-06-33</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.6.756.9613 -> 16.7.758.4427</li>
						<li>PBE: 16.8.760.0495 -> 16.8.760.3214</li>
					</ul>
				DDragon: 16.6.1 -> 16.7.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-04-01 12-08-39</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.7.758.4427 -> 16.8.760.0495</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-03-31 10-40-36</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-03-30 12-20-42</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-03-29 12-06-08</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-03-28 13-01-12</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.7.758.0961 -> 16.7.758.4427</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-03-27 11-35-53</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: Within-patch change</li>
						<li>PBE: 16.7.757.7167 -> 16.7.758.0961</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-03-26 11-42-29</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.6.756.0931 -> 16.6.756.9613</li>
						<li>PBE: 16.7.757.1827 -> 16.7.757.7167</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-03-25 11-21-46</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.7.756.6787 -> 16.7.757.1827</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-03-25 00-15-37</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.7.756.0165 -> 16.7.756.6787</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-03-23 18-15-35</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-03-22 11-58-28</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-03-21 13-33-25</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.6.755.2788 -> 16.6.756.0931 (No changes)</li>
						<li>PBE: 16.7.755.4953 -> 16.7.756.0165</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-03-20 11-51-26</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.6.753.8272 -> 16.6.755.2788</li>
						<li>PBE: 16.7.755.0570 -> 16.7.755.4953</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-03-19 12-20-50</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.5.752.7101 -> 16.6.753.8272</li>
						<li>PBE: 16.7.754.5796 -> 16.7.755.0570</li>
					</ul>
				DDragon: 16.5.1 -> 16.6.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-03-18 10-02-22</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.6.753.4734 -> 16.7.754.5796</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-03-17 11-50-16</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-03-15 10-50-39</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-03-14 11-07-52</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.6.753.1727 -> 16.6.753.4734 (No changes)</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-03-13 11-18-36</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.6.752.8861 -> 16.6.753.1727</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-03-12 10-04-37</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.5.751.9084 -> 16.5.752.7101 (No changes)</li>
						<li>PBE: 16.6.752.5789 -> 16.6.752.8861</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-03-11 10-30-34</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.6.752.2134 -> 16.6.752.5789</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-03-10 08-51-51</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.5.751.1533 -> 16.5.751.9084</li>
						<li>PBE: 16.6.751.7822 -> 16.6.752.2134</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-03-09 11-27-09</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-03-08 10-37-04</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-03-07 11-05-36</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.6.751.4335 -> 16.6.751.7822</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-03-06 08-56-44</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.5.749.6037 -> 16.5.751.1533 (No changes)</li>
						<li>PBE: 16.6.751.0549 -> 16.6.751.4335</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-03-05 16-03-29</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.4.748.0682 -> 16.5.749.6037</li>
						<li>PBE: 16.6.750.6406 -> 16.6.751.0549</li>
					</ul>
				DDragon: 16.4.1 -> 16.5.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-03-04 12-11-26</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: Within-patch change</li>
					</ul>
				Fix Arena data value key lost issue
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-03-04 11-26-48</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.5.749.6037 -> 16.6.750.6406</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-03-03 11-04-49</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-03-02 12-01-26</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-03-01 12-39-52</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-02-28 12-27-09</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.5.749.2875 -> 16.5.749.6037</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-02-28 01-46-40</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.5.749.0870 -> 16.5.749.2875</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-02-27 14-55-46</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-02-26 10-55-45</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.5.748.7381 -> 16.5.749.0870</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-02-25 10-40-35</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.5.748.4327 -> 16.5.748.7381</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-02-24 12-25-19</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.5.747.9730 -> 16.5.748.4327</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-02-23 14-14-06</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-02-22 18-48-35</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.4.746.5697 -> 16.4.748.0682 (No changes)</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-02-21 10-55-25</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.5.747.6431 -> 16.5.747.9730</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-02-20 10-18-08</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.3.745.7600 -> 16.4.746.5697</li>
						<li>PBE: 16.5.747.3672 -> 16.5.747.6431 (No changes)</li>
					</ul>
				DDragon: 16.3.1 -> 16.4.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-02-19 08-15-02</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.4.746.5697 -> 16.5.747.3672</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-02-17 10-23-49</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-02-16 14-14-47</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-02-14 08-07-38</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.4.746.1661 -> 16.4.746.5697 (No changes)</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-02-13 08-58-33</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.4.746.0011 -> 16.4.746.1661 (No changes)</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-02-12 09-43-11</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.4.745.5141 -> 16.4.746.0011</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-02-11 15-18-13</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.3.744.7656 -> 16.3.745.7600</li>
						<li>PBE: 16.4.745.2401 -> 16.4.745.5141</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-02-10 09-10-36</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.4.744.7202 -> 16.4.745.2401</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-02-09 20-54-41</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-02-08 10-41-34</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-02-07 11-00-39</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.3.742.6169 -> 16.3.744.7656 (No changes)</li>
						<li>PBE: 16.4.744.3683 -> 16.4.744.7202</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-02-06 08-24-52</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: Within-patch change</li>
						<li>PBE: 16.4.743.9818 -> 16.4.744.3683</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-02-05 09-13-52</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.2.741.3171 -> 16.3.742.6169</li>
						<li>PBE: 16.4.743.6309 -> 16.4.743.9818</li>
					</ul>
				DDragon: 16.2.1 -> 16.3.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-02-04 11-02-57</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.3.742.6986 -> 16.4.743.6309</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-02-03 11-11-44</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-02-02 10-15-29</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-02-01 12-47-07</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-01-31 08-15-03</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.3.742.2410 -> 16.3.742.6986</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-01-31 00-25-41</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.3.742.0225 -> 16.3.742.2410</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-01-29 08-07-07</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.3.741.6505 -> 16.3.742.0225</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-01-28 15-28-13</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.2.740.1491 -> 16.2.741.3171</li>
						<li>PBE: 16.3.741.2792 -> 16.3.741.6505</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-01-27 11-19-26</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.3.740.9817 -> 16.3.741.2792</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-01-26 12-16-44</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-01-25 15-34-41</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.3.740.8052 -> 16.3.740.9817</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-01-24 10-27-02</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.3.740.1963 -> 16.3.740.8052</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-01-23 17-09-06</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.1.737.4870 -> 16.2.740.1491</li>
						<li>PBE: 16.3.740.0805 -> 16.3.740.1963</li>
					</ul>
				DDragon: 16.1.1 -> 16.2.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-01-22 08-37-36</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.2.738.9684 -> 16.3.740.0805</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-01-21 14-11-47</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-01-20 14-26-58</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-01-19 18-21-50</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-01-18 12-51-28</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-01-17 13-55-08</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.2.738.6375 -> 16.2.738.9684</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-01-16 09-26-16</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.2.738.4450 -> 16.2.738.6375</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-01-15 09-42-06</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.2.738.1270 -> 16.2.738.4450</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-01-14 23-55-24</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.2.737.7400 -> 16.2.738.1270</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-01-14 11-04-52</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: Within-patch change</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-01-13 10-21-07</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.2.737.3033 -> 16.2.737.7400</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-01-12 10-21-50</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: Within-patch change</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-01-11 10-29-44</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 16.1.737.1049 -> 16.1.737.4870</li>
						<li>PBE: Within-patch change</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-01-10 11-22-17</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: Within-patch change</li>
						<li>PBE: 16.2.737.0059 -> 16.2.737.3033</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-01-09 11-37-28</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.24.734.7485 -> 16.1.737.1049</li>
						<li>PBE: 16.2.736.6411 -> 16.2.737.0059</li>
					</ul>
				DDragon: 15.24.1 -> 16.1.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-01-08 12-35-55</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.1.734.5787 -> 16.2.736.6411</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-01-07 111-08-57</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-01-06 09-28-50</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-01-05 13-19-56</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-01-04 12-26-11</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2026-01-03 12-14-00</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-12-31 12-53-30</td>
			<td style="text-align:center;">1/1</td>
			<td>No changes<br>Optimized target file reading and writing strategy</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-12-30 09-22-20</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-12-29 11-31-04</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-12-28 12-11-14</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-12-27 12-17-52</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-12-26 11-44-31</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-12-25 11-22-18</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-12-24 13-14-22</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-12-23 19-21-33</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-12-22 14-11-51</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-12-21 10-43-26</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-12-20 12-42-47</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.1.734.3076 -> 16.1.734.5787</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-12-20 10-01-49</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.24.733.6673 -> 15.24.734.7485</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-12-19 11-23-22</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: Within-patch change</li>
						<li>PBE: 16.1.734.1525 -> 16.1.734.3076 (No changes)</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-12-18 11-50-03</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.24.733.5841 -> 15.24.733.6673 (No changes)</li>
						<li>PBE: 16.1.733.8063 -> 16.1.734.1525</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-12-17 12-25-34</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.1.733.1276 -> 16.1.733.8063</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-12-16 10-58-08</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.24.732.0064 -> 15.24.733.5841</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-12-15 11-01-43</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-12-14 12-13-19</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-12-13 11-48-00</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.1.732.8118 -> 16.1.733.1276</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-12-12 11-40-59</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.1.732.5430 -> 16.1.732.8118</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-12-11 11-36-26</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: Within-patch change</li>
						<li>PBE: 16.1.732.1583 -> 16.1.732.5430</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-12-10 11-31-43</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.24.731.5210 -> 15.24.732.0064</li>
						<li>PBE: 16.1.731.8247 -> 16.1.732.1583</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-12-09 12-23-42</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 16.1.731.4092 -> 16.1.731.8247</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-12-08 12-28-45</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-12-07 12-07-34</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-12-06 12-10-27</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.24.730.7955 -> 15.24.731.5210 (No changes)</li>
						<li>PBE: 16.1.731.0487 -> 16.1.731.4092</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-12-05 11-04-33</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: Within-patch change</li>
						<li>PBE: 16.1.730.7246 -> 16.1.731.0487</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-12-04 11-31-47<br>2025-12-04 13-28-03</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.23.728.3286 -> 15.24.730.7955</li>
						<li>PBE: 16.1.730.3587 -> 16.1.730.7246</li>
					</ul>
				DDragon: 15.23.1 -> 15.24.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-12-03 09-15-21</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.24.729.3078 -> 16.1.730.3587</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-12-02 11-24-00</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-12-01 11-07-00</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-11-30 12-02-40</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-11-29 12-06-29</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-11-28 10-23-43</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-11-27 11-13-14</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.24.729.0015 -> 15.24.729.3078</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-11-26 10-16-45</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.24.728.6646 -> 15.24.729.0015</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-11-25 08-56-00</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: Within-patch change</li>
						<li>PBE: 15.24.728.2175 -> 15.24.728.6646</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-11-24 11-54-09</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-11-23 13-41-51</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.23.726.9074 -> 15.23.728.3286</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-11-22 10-23-59</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.24.727.8478 -> 15.24.728.2175</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-11-21 10-33-31</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.24.727.5117 -> 15.24.727.8478</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-11-20 10-03-49</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.22.724.5161 -> 15.23.726.9074</li>
						<li>PBE: 15.24.727.1934 -> 15.24.727.5117</li>
					</ul>
				DDragon: 15.22.1 -> 15.23.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-11-19 10-48-11</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.23.726.3988 -> 15.24.727.1934</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-11-18 10-38-08</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-11-17 11-46-17</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-11-16 10-44-40</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-11-15 11-25-12</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.23.726.1251 -> 15.23.726.3988</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-11-14 12-05-04</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.23.725.9269 -> 15.23.726.1251</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-11-13 12-04-32</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.23.725.6119 -> 15.23.725.9269</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-11-12 08-14-56</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.23.725.3534 -> 15.23.725.6119</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-11-11 10-18-18</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.23.725.0075 -> 15.23.725.3534</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-11-10 12-02-05</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-11-09 13-04-32</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-11-08 13-01-44</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.23.724.6889 -> 15.23.725.0075</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-11-07 10-20-09</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.22.723.8534 -> 15.22.724.5161 (No changes)</li>
						<li>PBE: 15.23.724.3860 -> 15.23.724.6889</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-11-06 13-10-51</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.21.721.8442 -> 15.22.723.8534</li>
						<li>PBE: 15.23.724.0903 -> 15.23.724.3860</li>
					</ul>
				DDragon: 15.21.1 -> 15.22.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-11-05 11-26-32</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.22.723.1955 -> 15.23.724.0903</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-11-04 09-11-51</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-11-03 11-29-59</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-11-02 13-57-26</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-11-01 15-21-24</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.22.722.9194 -> 15.22.723.1955</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-10-31 11-23-14</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.22.722.7762 -> 15.22.722.9194</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-10-30 12-08-23</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.22.722.4293 -> 15.22.722.7762</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-10-29 12-24-11</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: Within-patch change</li>
						<li>PBE: 15.22.722.0805 -> 15.22.722.4293</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-10-28 08-53-51</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.22.721.6799 -> 15.22.722.0805</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-10-27 15-06-12</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-10-26 14-22-58</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.21.721.4012 -> 15.21.721.8442</li>
						<li>PBE: Within-patch change</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-10-25 12-51-13</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.22.721.3203 -> 15.22.721.6799</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-10-24 13-30-31</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.20.719.0545 -> 15.21.721.4012</li>
						<li>PBE: 15.22.720.6622 -> 15.22.721.3203</li>
					</ul>
				DDragon: 15.20.1 -> 15.21.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-10-23 10-09-19</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-10-22 12-09-44</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.21.720.0925 -> 15.22.720.6622</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-10-21 12-40-10</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-10-20 13-57-40</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-10-19 15-24-48</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-10-18 16-11-53</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.21.719.7278 -> 15.21.720.0925 (No changes)</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-10-18 12-57-43</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-10-17 11-55-53</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.21.719.3255 -> 15.21.719.7278</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-10-16 11-16-13</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.21.718.9689 -> 15.21.719.3255</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-10-15 09-56-35</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.20.717.2831 -> 15.20.719.0545 (No changes)</li>
						<li>PBE: 15.21.718.6702 -> 15.21.718.9689</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-10-14 09-19-31</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.21.718.2866 -> 15.21.718.6702</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-10-12 11-42-43</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-10-11 12-11-26</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.21.718.1050 -> 15.21.718.2866</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-10-10 11-19-35</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.21.717.7546 -> 15.21.718.1050</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-10-09 12-33-02<br>2025-10-09 12-40-07</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.19.715.1836 -> 15.20.717.2831</li>
						<li>PBE: 15.21.717.4084 -> 15.21.717.7546</li>
					</ul>
				DDragon: 15.19.1 -> 15.20.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-10-08 08-46-25</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.20.717.0001 -> 15.21.717.4084</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-10-07 12-19-26</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-10-06 14-53-29</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-10-05 14-32-22</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-10-04 12-38-05</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.20.716.5088 -> 15.20.717.0001</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-10-03 12-00-07</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.20.716.3572 -> 15.20.716.5088</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-10-02 09-49-12</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.20.716.1216 -> 15.20.716.3572</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-10-01 10-51-19</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.20.715.7017 -> 15.20.716.1216</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-09-30 09-00-55</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.20.715.3406 -> 15.20.715.7017</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-09-29 11-00-55</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-09-28 10-59-39</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-09-27 11-09-66</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.19.714.7225 -> 15.19.715.1836</li>
						<li>PBE: 15.20.715.0146 -> 15.20.715.3406</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-09-26 09-51-37</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.19.713.5912 -> 15.19.714.7225 (No changes)</li>
						<li>PBE: 15.20.714.6752 -> 15.20.715.0146</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-09-25 10-43-49</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.18.710.2811 -> 15.19.713.5912</li>
						<li>PBE: 15.20.714.3437 -> 15.20.714.6752</li>
					</ul>
				DDragon: 15.18.1 -> 15.19.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-09-24 11-10-47</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.19.714.1669 -> 15.20.714.3437</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-09-23 10-16-51</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.19.713.5912 -> 15.19.714.1669 (No changes)</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-09-22 11-33-49</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-09-21 11-38-03</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-09-20 12-07-22</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.19.713.3141 -> 15.19.713.5912</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-09-19 12-52-24</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.19.713.0952 -> 15.19.713.3141</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-09-18 11-58-49</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.19.712.7373 -> 15.19.713.0952</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-09-17 11-25-34</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.19.712.3994 -> 15.19.712.7373</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-09-16 08-38-32</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.19.712.0517 -> 15.19.712.3994</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-09-15 12-46-44</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-09-14 12-35-34</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-09-13 14-06-49</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.19.711.2875 -> 15.19.711.6848</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-09-12 11-58-31</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.19.710.8378 -> 15.19.711.2875</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-09-11 10-40-25</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: Within-patch change</li>
						<li>PBE: 15.19.710.8378 -> 15.19.711.2875</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-09-10 14-17-38</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.17.708.5788 -> 15.18.710.2811</li>
						<li>PBE: 15.18.710.2811 -> 15.19.710.8378</li>
					</ul>
				DDragon: 15.17.1 -> 15.18.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-09-09 09-27-39</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-09-08 09-22-09</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-09-07 09-14-28</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-09-06 16-20-04</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.18.709.5951 -> 15.18.710.2811</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-09-05 15-37-04</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.18.709.4374 -> 15.18.709.5951</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-09-04 07-21-43</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.18.709.0686 -> 15.18.709.4374</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-09-03 08-16-01</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.18.708.5094 -> 15.18.709.0686</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-09-02 08-50-27</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-09-01 15-29-11</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-08-30 11-29-44</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.17.708.2856 -> 15.17.708.5788</li>
						<li>PBE: 15.18.708.1590 -> 15.18.708.5094</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-08-29 16-41-11</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.17.706.7412 -> 15.17.708.2856 (No changes)</li>
						<li>PBE: 15.18.707.8187 -> 15.18.708.1590</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-08-28 06-11-25</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.16.706.7476 -> 15.17.706.7412</li>
						<li>PBE: 15.18.707.4612 -> 15.18.707.8187</li>
					</ul>
				DDragon: 15.16.1 -> 15.17.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-08-27 05-38-34</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.17.706.7412 -> 15.18.707.4612</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-08-26 10-08-11</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-08-25 16-59-33</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-08-24 16-43-51</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-08-23 17-17-27</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.16.704.6097 -> 15.16.706.7476</li>
						<li>PBE: 15.17.706.4877 -> 15.17.706.7412 (No changes)</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-08-22 17-15-39</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.17.705.9714 -> 15.17.706.4877</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-08-21 13-03-54</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.17.705.6032 -> 15.17.705.9714</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-08-20 10-29-01</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.17.705.2782 -> 15.17.705.6032</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-08-19 10-05-39</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.17.704.8456 -> 15.17.705.2782</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-08-18 13-07-17</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-08-17 15-41-16</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-08-16 13-45-39</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.17.704.4645 -> 15.17.704.8456</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-08-15 12-52-22</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.16.704.1925 -> 15.16.704.6097 (No changes)</li>
						<li>PBE: 15.17.704.1025 -> 15.17.704.4645</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-08-14 13-12-02</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.15.701.6241 -> 15.16.704.1925</li>
						<li>PBE: 15.17.703.8394 -> 15.17.704.1025</li>
					</ul>
				DDragon: 15.15.1 -> 15.16.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-08-13 12-58-57</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.16.702.7993 -> 15.17.703.8394</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-08-12 10-54-14</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-08-11 12-11-04</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-08-09 16-06-40</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.16.702.3198 -> 15.16.702.7993</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-08-08 11-01-03</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.16.702.2074 -> 15.16.702.3198</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-08-08 00-27-00</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.16.701.8668 -> 15.16.702.2074</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-08-07 11-48-41</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-08-06 11-27-45</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.16.701.5567 -> 15.16.701.8668</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-08-05 09-48-45</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.15.699.7589 -> 15.15.701.6241</li>
						<li>PBE: 15.16.701.0768 -> 15.16.701.5567</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-08-04 11-13-34</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-08-02 11-38-20</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: Within-patch change</li>
						<li>PBE: 15.16.700.7183 -> 15.16.701.0768</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-08-01 10-38-10</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.16.699.9638 -> 15.16.700.7183</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-07-31 14-37-01</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.14.697.2104 -> 15.15.699.7589</li>
						<li>PBE: Within-patch change</li>
					</ul>
				DDragon: 15.14.1 -> 15.15.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-07-30 06-21-22</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.15.699.0780 -> 15.15.699.9638</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-07-29 12-22-59</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-07-28 13-06-09</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-07-26 13-06-09</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.15.698.8035 -> 15.15.699.0780</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-07-25 13-01-11</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.15.698.5166 -> 15.15.698.8035</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-07-24 14-41-57</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.15.698.1586 -> 15.15.698.5166</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-07-23 13-07-25</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.15.697.7929 -> 15.15.698.1586</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-07-22 09-18-18</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.14.695.3589 -> 15.14.697.2104</li>
						<li>PBE: 15.15.697.4407 -> 15.15.697.7929</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-07-20 17-39-49</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-07-19 10-53-33</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.15.696.9777 -> 15.15.697.4407</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-07-18 11-07-58</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.15.696.6604 -> 15.15.696.9777</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-07-17 11-01-27</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.15.696.3147 -> 15.15.696.6604</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-07-16 18-57-57</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.13.693.4876 -> 15.14.695.3589</li>
						<li>PBE: 15.14.695.3589 -> 15.15.696.3147</li>
					</ul>
				DDragon: 15.13.1 -> 15.14.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-07-15 08-18-27</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-07-13 18-41-34</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-07-12 11-33-51</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.14.695.0646 -> 15.14.695.3589 (No changes)</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-07-11 16-37-50</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.14.695.0510 -> 15.14.695.0646 (No changes)</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-07-10 16-01-10</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.14.694.6554 -> 15.14.695.0510</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-07-10 15-03-19</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-07-09 15-53-40</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.14.694.3287 -> 15.14.694.6554</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-07-08 10-03-29</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.14.693.3762 -> 15.14.694.3287</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-07-07 15-34-22</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-07-05 16-18-16</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-07-04 15-29-24</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-07-03 13-29-18</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-07-02 16-14-55</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-07-01 10-37-56</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-06-30 15-04-34</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-06-29 11-32-44</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-06-28 16-06-33</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.13.693.1306 -> 15.13.693.4876 (No changes)</li>
						<li>PBE: 15.14.693.0629 -> 15.14.693.3762</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-06-27 14-35-47</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.13.692.4165 -> 15.13.693.1306 (No changes)</li>
						<li>PBE: 15.14.692.6968 -> 15.14.693.0629</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-06-26 06-21-57</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.12.688.6522 -> 15.13.692.4165</li>
						<li>PBE: 15.14.692.3467 -> 15.14.692.6968</li>
					</ul>
				DDragon: 15.12.1 -> 15.13.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-06-25 08-42-52</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.13.691.5933 -> 15.14.692.3467</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-06-24 12-20-33</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-06-23 15-47-36</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-06-22 14-58-41</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-06-21 12-05-13</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.13.690.6379 -> 15.13.691.5933</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-06-20 14-46-39</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-06-19 16-45-06</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.13.690.4611 -> 15.13.690.6379</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-06-18 15-29-17</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.13.690.0843 -> 15.13.690.4611</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-06-17 09-15-40</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.13.689.5429 -> 15.13.690.0843</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-06-16 14-06-05</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-06-15 17-12-39</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-06-14 13-25-58</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: Within-patch change</li>
						<li>PBE: 15.13.689.1960 -> 15.13.689.5429</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-06-13 14-24-58</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.13.688.8229 -> 15.13.689.1960</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-06-12 13-56-38</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.11.685.5259 -> 15.12.688.6522</li>
						<li>PBE: 15.13.688.4089 -> 15.13.688.8229</li>
					</ul>
				DDragon: 15.11.1 -> 15.12.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-06-11 07-16-25</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.12.688.2594 -> 15.13.688.4089</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-06-10 15-07-11</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.12.687.7272 -> 15.12.688.2594</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-06-09 14-32-41</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-06-08 18-11-16</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-06-07 11-46-34</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.12.687.0698 -> 15.12.687.7272</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-06-06 18-06-59</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.12.686.8545 -> 15.12.687.0698</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-06-05 15-57-09</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.12.686.5277 -> 15.12.686.8545</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-06-05 12-40-06</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-06-04 13-13-58</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.12.686.0381 -> 15.12.686.5277</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-06-04 05-31-26</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.12.685.7372 -> 15.12.686.0381</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-06-03 21-38-04</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes<br>Status has been error all day long</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-06-02 12-36-22</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.11.684.1658 -> 15.11.685.5259</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-05-31 08-28-15</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.12.685.3794 -> 15.12.685.7372</li>
					</ul>
				A rollback to 15.11.685.5259 was performed
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-05-30 06-48-14</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.10.680.4378 -> 15.11.684.1658</li>
						<li>PBE: 15.12.685.0388 -> 15.12.685.3794</li>
					</ul>
				DDragon: 15.10.1 -> 15.11.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-05-29 08-29-46</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.11.683.7962 -> 15.12.685.0388</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-05-28 16-29-17</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-05-27 12-27-42</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-05-26 14-50-43</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-05-25 10-21-57</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-05-24 16-06-47</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.11.683.5961 -> 15.11.683.7962</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-05-23 15-41-24</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.11.683.2802 -> 15.11.683.5961</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-05-22 09-17-22</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.11.683.0700 -> 15.11.683.2802</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-05-21 09-01-03</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.11.682.6364 -> 15.11.683.0700</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-05-20 09-43-03</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.11.682.1826 -> 15.11.682.6364</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-05-19 15-43-44</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-05-18 18-32-19</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-05-17 17-01-19</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.11.681.8089 -> 15.11.682.1826</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-05-16 07-33-33</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.11.681.4559 -> 15.11.681.8089</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-05-15 15-45-26</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.9.678.1456 -> 15.10.680.4378</li>
						<li>PBE: 15.11.680.9660 -> 15.11.681.4559</li>
					</ul>
				DDragon: 15.9.1 -> 15.10.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-05-14 10-43-32</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.10.680.1029 -> 15.11.680.9660</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-05-13 10-17-56</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: Within-patch change</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-05-12 15-34-54</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-05-11 13-40-37</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-05-10 13-42-41</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.10.679.7563 -> 15.10.680.1029</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-05-09 12-43-18</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.10.679.5437 -> 15.10.679.7563</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-05-08 12-20-24</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.10.679.2946 -> 15.10.679.5437</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-05-07 09-30-42</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.10.678.8835 -> 15.10.679.2946</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-05-06 09-10-58</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: Within-patch change</li>
						<li>PBE: 15.10.678.5711 -> 15.10.678.8835</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-05-05 10-37-45</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-05-03 08-46-40</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: Within-patch change</li>
						<li>PBE: 15.10.678.3933 -> 15.10.678.5711</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-05-02 18-55-05</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.9.678.0398 -> 15.9.678.1456 (No changes)</li>
						<li>PBE: 15.10.677.9841 -> 15.10.678.3933</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-05-01 09-37-05</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.8.675.0010 -> 15.9.678.0398</li>
						<li>PBE: 15.10.677.6592 -> 15.10.677.9841</li>
					</ul>
				DDragon: 15.8.1 -> 15.9.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-04-30 06-30-43</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: Within-patch change</li>
						<li>PBE: 15.9.677.3888 -> 15.10.677.6592</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-04-29 09-01-36</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.9.676.7530 -> 15.9.677.3888</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-04-28 11-16-02</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-04-27 12-29-27</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-04-26 19-59-41</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.9.676.4067 -> 15.9.676.7530 (No changes)</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-04-25 14-36-28</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.9.675.9232 -> 15.9.676.4067</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-04-24 11-41-56</td>
			<td style="text-align:center;">1/2/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-04-23 12-34-40</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.9.675.5899 -> 15.9.675.9232</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-04-22 09-21-52</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.9.675.3566 -> 15.9.675.5899</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-04-20 10-48-28</td>
			<td style="text-align:center;">1/1/1</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-04-19 09-09-55</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.8.674.8619 -> 15.8.675.0010</li>
						<li>PBE: 15.9.674.9300 -> 15.9.675.3566</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-04-18 19-25-12</td>
			<td style="text-align:center;">1/2/1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.8.673.8244 -> 15.8.674.8619</li>
						<li>PBE: 15.9.674.5103 -> 15.9.674.9300</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-04-17 08-38-45</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.7.672.4034 -> 15.8.637.8244</li>
						<li>PBE: 15.9.674.0918 -> 15.9.674.5103</li>
					</ul>
				DDragon: 15.7.1 -> 15.8.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-04-16 05-16-53</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.8.673.3603 -> 15.9.674.0918</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-04-15 09-41-50</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-04-14 10-05-56</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-04-13 10-44-46</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.8.672.4745 -> 15.8.673.3603</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-04-12 09-20-31</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-04-11 15-52-17</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.8.672.3203 -> 15.8.672.4745</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-04-10 14-24-52</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.7.670.3172 -> 15.7.672.4034</li>
						<li>PBE: 15.8.672.0699 -> 15.8.672.3203</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-04-09 16-03-21</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.8.671.4054 -> 15.8.672.0699</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-04-08 11-26-05</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.8.670.9586 -> 15.8.671.4054</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-04-07 17-55-02</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-04-06 20-06-05</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-04-05 12-30-37</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.8.670.7350 -> 15.8.670.9586</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-04-04 14-25-54</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.8.670.2608 -> 15.8.670.7350</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-04-03 13-23-12</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.6.668.2516 -> 15.7.670.3172</li>
						<li>PBE: 15.8.669.8845 -> 15.8.670.2608</li>
					</ul>
				DDragon: 15.6.1 -> 15.7.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-04-02 14-41-58</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.7.669.0024 -> 15.8.669.8845</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-04-01 42203</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-03-31 13-13-51</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-03-30 19-30-21</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-03-29 19-07-17</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.7.668.6919 -> 15.7.669.0024</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-03-28 16-38-24</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.7.668.5250 -> 15.7.668.6919</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-03-27 16-20-26</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.7.668.1220 -> 15.7.668.5250</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-03-26 18-00-48</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.6.667.3303 -> 15.6.668.2516</li>
						<li>PBE: 15.7.667.7348 -> 15.7.668.1220</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-03-25 08-43-44</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.7.667.4433 -> 15.7.667.7348</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-03-24 18-12-51</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-03-23 17-53-48</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-03-22 15-39-09</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.6.667.0359 -> 15.6.667.3303 (No changes)</li>
						<li>PBE: 15.7.666.9462 -> 15.7.667.4433</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-03-21 16-09-15</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.6.664.9480 -> 15.6.667.0359 (No changes)</li>
						<li>PBE: 15.7.666.4703 -> 15.7.666.9462</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-03-20 07-24-08</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.5.662.6652 -> 15.6.664.9480</li>
						<li>PBE: 15.7.666.0633 -> 15.7.666.4703</li>
					</ul>
				DDragon: 15.5.1 -> 15.6.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-03-19 08-51-24</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: Within-patch change</li>
						<li>PBE: 15.6.664.9480 -> 15.7.666.0633</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-03-18 16-28-59</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-03-17 12-49-30</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-03-16 15-31-38</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-03-15 12-51-09</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.6.664.7029 -> 15.6.664.9480</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-03-14 11-48-34</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.6.664.3986 -> 15.6.664.7029</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-03-13 19-02-56</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.6.664.0087 -> 15.6.664.3986</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-03-12 09-07-59</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.6.663.6551 -> 15.6.664.0087</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-03-11 10-54-14</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.6.663.4919 -> 15.6.663.6551</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-03-10 18-52-14</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.6.663.2500 -> 15.6.663.4919</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-03-08 17-40-39</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.6.662.8385 -> 15.6.663.2500</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-03-07 13-01-53</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.6.662.4795 -> 15.6.662.8385</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-03-06 13-03-27</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.4.657.5386 -> 15.4.657.5386</li>
						<li>PBE: 15.6.662.1093 -> 15.6.662.4795</li>
					</ul>
				DDragon: 15.4.1 -> 15.5.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-03-05 12-51-41</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.5.661.4445 -> 15.6.662.1093</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-03-04 11-38-09</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-03-03 15-06-18</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-03-01 19-58-48</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.5.660.7315 -> 15.5.661.4445</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-02-28 14-52-45</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-02-27 19-24-37</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.5.659.7896 -> 15.5.660.7315</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-02-26 20-17-20</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-02-25 08-38-37</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.5.659.2793 -> 15.5.659.7896</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-02-24 15-43-45</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-02-23 14-28-29</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-02-22 13-23-41</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.5.658.8940 -> 15.5.659.2793</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-02-21 13-57-11</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.3.656.4086 -> 15.4.657.5386</li>
						<li>PBE: 15.5.658.5826 -> 15.5.658.8940</li>
					</ul>
				DDragon: 15.3.1 -> 15.4.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-02-20 11-40-37</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.4.657.2167 -> 15.5.658.5826</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-02-19 14-27-32</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-02-18 09-16-05</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-02-17 15-08-55</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-02-16 14-38-51</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-02-15 11-36-50</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.4.656.8637 -> 15.4.657.2167 (No changes)</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-02-14 10-39-02</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.4.656.7010 -> 15.4.656.8637</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-02-13 11-30-39</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.3.654.0407 -> 15.3.656.4086</li>
						<li>PBE: 15.4.656.3270 -> 15.4.656.7010</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-02-12 13-00-07</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.4.655.9718 -> 15.4.656.3270</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-02-11 11-04-02</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.4.655.6208 -> 15.4.655.9718</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-02-10 13-13-17</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-02-09 10-11-47</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-02-08 12-12-25</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.4.655.3186 -> 15.4.655.6208</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-02-07 10-34-00</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.4.654.9935 -> 15.4.655.3186</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-02-06 11-44-54</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.2.652.1536 -> 15.3.654.0407</li>
						<li>PBE: 15.4.654.6584 -> 15.4.654.9935</li>
					</ul>
				DDragon: 15.2.1 -> 15.3.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-02-05 13-18-26</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.3.653.8418 -> 15.4.654.6584</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-02-05 09-54-34</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-02-04 12-32-29</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-02-02 11-15-26</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-02-01 10-52-11</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.3.653.5989 -> 15.3.653.8418 (No changes)</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-01-31 08-44-09</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.3.653.4988 -> 15.3.653.5989 (No changes)</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-01-30 08-20-57</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.3.653.1495 -> 15.3.653.4988</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-01-29 10-26-25</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.3.652.8380 -> 15.3.653.1495</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-01-28 17-00-18</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.3.652.4977 -> 15.3.652.8380</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-01-27 09-21-17</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: Within-patch change</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-01-26 11-22-20</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-01-25 09-41-24</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.3.651.7934 -> 15.3.652.4977</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-01-24 09-34-39</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.1.649.4112 -> 15.2.652.1536</li>
					</ul>
				DDragon: 15.1.1 -> 15.2.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-01-23 08-05-21</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.2.651.4222 -> 15.3.651.7934</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-01-22 10-22-37</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.2.650.8017 -> 15.2.651.4222</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-01-21 08-06-51</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-01-20 11-22-32</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-01-18 09-39-06</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.2.650.1522 -> 15.2.650.8017 (No changes)</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-01-17 10-23-04</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.2.650.0203 -> 15.2.650.1522</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-01-16 11-06-57</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.2.649.6264 -> 15.2.650.0203</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-01-15 09-08-43</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 15.1.648.3927 -> 15.1.649.4112</li>
						<li>PBE: 15.2.649.2690 -> 15.2.649.6264</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-01-14 09-00-29</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.2.648.8258 -> 15.2.649.2690</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-01-13 10-12-25</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-01-12 16-48-55</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-01-11 09-22-13</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: Within-patch change</li>
						<li>PBE: 15.2.648.5049 -> 15.2.648.8258</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-01-10 09-21-41</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 14.24.644.2327 -> 15.1.648.3927</li>
						<li>PBE: 15.2.648.1842 -> 15.2.648.5049</li>
					</ul>
				DDragon: 14.24.1 -> 15.1.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-01-09 13-10-57</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.1.645.7528 -> 15.2.648.1842</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-01-08 09-54-18</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-01-07 09-18-07</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.1.645.4557 -> 15.1.645.7528 (No changes)</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-01-06 12-32-41</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2025-01-03 13-15-16</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-12-31 12-41-41</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-12-30 11-22-22</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-12-29 17-54-06</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-12-28 17-28-36</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-12-26 11-18-55</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-12-25 20-15-20</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-12-24 17-41-03</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-12-23 09-44-57</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-12-21 14-56-11</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.1.645.0750 -> 15.1.645.4557 (No changes)</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-12-20 12-33-27</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.1.644.9121 -> 15.1.645.0750</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-12-19 10-41-03</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.1.644.5285 -> 15.1.644.9121</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-12-18 09-01-05<br>2024-12-18 16-10-42</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.1.644.1436 -> 15.1.644.5285</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-12-17 10-51-36</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 14.24.643.5128 -> 14.24.644.2327</li>
						<li>PBE: 15.1.643.6871 -> 15.1.644.1436</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-12-16 10-56-14</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-12-15 13-19-26</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: Within-patch change</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-12-14 12-48-51</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 14.24.642.1879 -> 14.24.643.5128</li>
						<li>PBE: 15.1.643.3112 -> 15.1.643.6871</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-12-13 11-51-42</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 15.1.643.0246 -> 15.1.643.3112</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-12-12 08-21-24</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 14.23.636.9832 -> 14.24.642.1879</li>
						<li>PBE: 15.1.642.5170 -> 15.1.643.0246</li>
					</ul>
				DDragon: 14.23.1 -> 14.24.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-12-11 09-13-27</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.24.642.1879 -> 15.1.642.5170</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-12-10 12-11-24</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.24.641.4734 -> 14.24.642.1879</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-12-09 17-50-24</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-12-08 09-43-42</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-12-07 13-48-54</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.24.640.9755 -> 14.24.641.4734</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-12-06 09-56-03</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.24.640.8481 -> 14.24.640.9755</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-12-05 09-36-00</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.24.640.4546 -> 14.24.640.8481</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-12-04 14-24-24</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.24.639.9772 -> 14.24.640.4546</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-12-03 07-36-56</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.24.639.1779 -> 14.24.639.9772</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-12-02 10-52-13</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-12-01 08-43-21</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-11-30 09-53-05</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-11-29 10-46-13</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-11-28 08-45-37</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.24.638.7297 -> 14.24.639.1779</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-11-27 11-36-11</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.23.635.6811 -> 14.24.638.7297</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-11-26 09-22-44</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-11-25 15-03-17</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-11-24 12-17-33</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-11-23 11-24-34</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-11-22 19-09-43</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-11-21 10-20-37</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 14.22.635.4945 -> 14.23.636.9832</li>
					</ul>
				DDragon: 14.22.1 -> 14.23.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-11-20 08-33-16</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-11-18 10-31-12</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-11-17 17-21-21</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-11-16 10-14-43</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.23.635.1542 -> 14.23.635.6811</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-11-15 13-41-28</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 14.22.633.1362 -> 14.22.635.4945</li>
						<li>PBE: 14.23.635.0412 -> 14.23.635.1542</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-11-14 10-50-25</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.23.634.6282 -> 14.23.635.0412</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-11-13 09-37-28</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.23.634.2658 -> 14.23.634.6282</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-11-12 08-30-41</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.23.632.8129 -> 14.23.634.2658</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-11-10 16-33-16</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-11-09 17-24-01</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-11-08 16-57-30</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-11-07 19-08-29</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 14.22.631.8255 -> 14.22.633.1362</li>
						<li>PBE: Within-patch change</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-11-06 19-23-31</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 14.21.630.3012 -> 14.22.631.8255</li>
						<li>PBE: 14.23.632.6552 -> 14.23.632.8129</li>
					</ul>
				DDragon: 14.21.1 -> 14.22.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-11-06 06-32-47/td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.22.631.5474 -> 14.23.632.6552</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-11-05 16-28-04</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-11-04 13-43-10</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-11-03 14-47-35</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-11-02 14-18-58</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.22.630.6204 -> 14.22.631.5474</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-11-01 10-53-29</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-10-31 10-38-37</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-10-30 10-46-32</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.22.630.2170 -> 14.22.630.6204</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-10-29 12-01-39</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 14.21.629.0951 -> 14.21.630.3012</li>
						<li>PBE: 14.22.629.7912 -> 14.22.630.2170</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-10-28 12-30-21</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-10-26 09-55-43</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.22.629.3932 -> 14.22.629.7912</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-10-25 08-10-49</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 14.21.627.5678 -> 14.21.629.0951</li>
						<li>PBE: 14.22.628.9473 -> 14.22.629.3932</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-10-24 09-33-46</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 14.20.623.6777 -> 14.21.627.5678</li>
						<li>PBE: 14.22.628.5783 -> 14.22.628.9473</li>
					</ul>
				DDragon: 14.20.1 -> 14.21.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-10-23 10-51-34<br>2024-10-23 11-53-15</td>
			<td style="text-align:center;">2<br>1</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.21.627.7131 -> 14.22.628.5783</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-10-22 13-46-11</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-10-21 08-17-22</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-10-19 09-52-52</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.21.627.1529 -> 14.21.627.7131</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-10-18 09-31-38</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.21.627.0095 -> 14.21.627.1529</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-10-17 08-57-52</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.21.626.6752 -> 14.21.627.0095</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-10-16 15-25-44</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.21.626.2932 -> 14.21.626.6752</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-10-15 11-31-21</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.21.625.8294 -> 14.21.626.2932</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-10-12 15-34-49</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.21.625.4872 -> 14.21.625.8294</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-10-11 14-56-06</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: Within-patch change</li>
						<li>PBE: 14.21.625.0325 -> 14.21.625.4872</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-10-10 08-28-43</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 14.19.622.3713 -> 14.20.623.6777</li>
						<li>PBE: 14.21.624.6390 -> 14.21.625.0325</li>
					</ul>
				DDragon: 14.19.1 -> 14.20.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-10-09 11-57-23</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.20.623.6777 -> 14.21.624.6390</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-10-08 13-21-35</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-10-06 15-01-09</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-10-05 14-47-42</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.20.623.3834 -> 14.20.623.6777</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-10-04 07-51-51</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.20.623.1768 -> 14.20.623.3834</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-10-03 11-11-02</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.20.622.8443 -> 14.20.623.1768</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-10-02 11-20-07</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 14.19.621.6353 -> 14.19.622.3713 (No changes)</li>
						<li>PBE: 14.20.622.4998 -> 14.20.622.8443</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-10-01 15-18-34</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.20.622.1890 -> 14.20.622.4998</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-09-28 15-21-48</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.20.621.7969 -> 14.20.622.1890</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-09-27 08-06-54</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 14.19.621.5079 -> 14.19.621.6353</li>
						<li>PBE: 14.20.621.3832 -> 14.20.621.7969</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-09-26 11-34-36</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 14.19.620.6549 -> 14.19.621.5079</li>
						<li>PBE: 14.20.620.9834 -> 14.20.621.3832</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-09-25 14-49-04</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 14.18.618.2357 -> 14.19.620.6549</li>
						<li>PBE: 14.19.620.2846 -> 14.20.620.9834</li>
					</ul>
				DDragon: 14.18.1 -> 14.19.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-09-24 10-53-48</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-09-23 20-41-28</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-09-22 16-52-12</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-09-21 12-32-30</td>
			<td style="text-align:center;">2</td>
			<td>No changes<br>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.19.619.6578 -> 14.19.620.2846</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-09-20 14-51-54</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.19.619.4277 -> 14.19.619.6578</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-09-19 14-49-31</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.19.619.0487 -> 14.19.619.4277</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-09-18 14-32-34</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 14.18.616.8335 -> 14.18.618.2357</li>
						<li>PBE: 14.19.618.7422 -> 14.19.619.0487</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-09-17 14-38-27</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: Within-patch change</li>
						<li>PBE: 14.19.618.4683 -> 14.19.618.7422</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-09-16 14-32-25</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-09-15 15-27-55</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-09-14 14-54-52</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.19.618.0628 -> 14.19.618.4683</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-09-13 15-19-09</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.19.617.6232 -> 14.19.618.0628</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-09-12 11-27-35</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: Within-patch change</li>
						<li>PBE: 14.19.617.2302 -> 14.19.617.6232</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-09-11 15-29-04</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 14.17.615.2328 -> 14.18.616.8335</li>
						<li>PBE: 14.18.616.1179 -> 14.19.617.2302</li>
					</ul>
				DDragon: 14.17.1 -> 14.18.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-09-07 09-14-47</td>
			<td style="text-align:center;">2</td>
			<td>No changes<br>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.18.615.6543 -> 14.18.616.1179</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-09-06 09-41-32</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.18.615.5074 -> 14.18.615.6543</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-09-05 11-34-01</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Latest: 14.17.614.2229 -> 14.17.615.2328</li>
						<li>PBE: 14.18.615.1246 -> 14.18.615.5074</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-09-04 11-01-52</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.18.614.5327 -> 14.18.615.1246</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-09-03 11-07-17</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-09-02 15-53-44</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-09-01 08-33-05</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-08-31 11-09-40</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.18.614.0438 -> 14.18.614.5327</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-08-30 15-58-35</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Live: 14.17.613.0973 -> 14.17.614.2229</li>
						<li>PBE: 14.18.613.6824 -> 14.18.614.0438</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-08-29 12-29-09</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.18.613.2466 -> 14.18.613.6824</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-08-28 16-39-11</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Live: 14.16.612.0449 -> 14.17.613.0973</li>
						<li>PBE: 14.17.613.0973 -> 14.18.613.2466</li>
					</ul>
				DDragon: 14.16.1 -> 14.17.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-08-27 14-02-47</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.17.612.1372 -> 14.17.613.0973</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-08-26 14-36-25</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-08-25 10-22-27</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-08-24 15-57-57</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.17.611.6594 -> 14.17.612.1372</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-08-23 11-39-55</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Live: 14.16.609.8277 -> 14.16.612.0449</li>
						<li>PBE: 14.17.611.5570 -> 14.17.611.6594</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-08-23 00-09-53</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.17.611.2020 -> 14.17.611.5570</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-08-22 11-45-17</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-08-21 09-45-42</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.17.610.8220 -> 14.17.611.2020</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-08-20 20-28-23</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.17.610.4181 -> 14.17.610.8220</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-08-19 16-00-12</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-08-17 15-31-29</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.17.610.2251 -> 14.17.610.4181</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-08-16 15-09-38</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Live: 14.16.608.5125 -> 14.16.609.8277</li>
						<li>PBE: 14.17.609.6970 -> 14.17.610.2251</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-08-15 11-19-26</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.17.609.2293 -> 14.17.609.6970</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-08-14 14-05-18</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Live: 14.15.607.0022 -> 14.16.608.5125</li>
						<li>PBE: 14.16.608.2339 -> 14.17.609.2293</li>
					</ul>
				DDragon: 14.15.1 -> 14.16.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-08-13 13-32-00</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-08-12 12-21-33</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-08-10 13-58-24</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.16.607.8165 -> 14.16.608.2339</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-08-09 12-08-03</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.16.607.7266 -> 14.16.607.8165</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-08-08 11-30-38</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.16.607.3447 -> 14.16.607.7266</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-08-07 13-09-13</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Live: 14.15.604.8769 -> 14.15.607.0022</li>
						<li>PBE: 14.16.607.0047 -> 14.16.607.3447</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-08-06 08-15-55</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.16.606.5728 -> 14.16.607.0047</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-08-05 10-52-23</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-08-04 16-45-51</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-08-03 10-17-00</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.16.606.2126 -> 14.16.606.5728</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-08-02 17-56-52</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Live: 14.14.603.4237 -> 14.15.604.8769</li>
						<li>PBE: 14.15.604.5966 -> 14.16.606.2126</li>
					</ul>
				DDragon: 14.14.1 -> 14.15.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-07-28 09-34-41</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: Within-patch change</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-07-27 11-07-37</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.15.604.2112 -> 14.15.604.5966</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-07-26 12-10-15</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.15.604.0538 -> 14.15.604.2112</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-07-25 12-15-43</td>
			<td style="text-align:center;">3</td>
			<td>测试：在手动输入两个来自相同文件夹的数据资源后，程序只将这个文件夹的所有数据资源比对一遍。（第20行。）<br>Test: After the user manually input two data resource files from the same folder, the program would check all data resources under this folder twice. (Line 20)</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-07-25 12-10-46</td>
			<td style="text-align:center;">3</td>
			<td>测试：在手动输入两个来自相同文件夹的数据资源后，程序会将这个文件夹的所有数据资源比对两遍。（第20和30行。）<br>Test: After the user manually input two data resource files from the same folder, the program would check all data resources under this folder twice. (Lines 20 and 30)</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-07-25 12-07-14</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.15.603.7114 -> 14.15.604.0538</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-07-24 10-18-08</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.15.603.4673 -> 14.15.603.7114</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-07-23 11-25-07</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Live: 14.14.602.7801 -> 14.14.603.4237</li>
						<li>PBE: 14.15.602.9795 -> 14.15.603.4673</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-07-22 19-04-33</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-07-21 12-29-45</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-07-20 11-45-38</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Live: 14.14.602.3371 -> 14.14.602.7801</li>
						<li>PBE: 14.15.602.6168 -> 14.15.602.9795</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-07-19 11-35-25</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.15.601.9512 -> 14.15.602.6168</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-07-18 10-37-36</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Live: 14.13.598.9749 -> 14.14.602.3371</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-07-17 12-34-40</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.14.601.6905 -> 14.15.601.9512</li>
					</ul>
				DDragon: 14.13.1 -> 14.14.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-07-16 09-46-42</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.14.600.9267 -> 14.14.601.6905</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-07-15 12-01-23/td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-07-14 12-20-49/td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-07-13 13-48-56</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: Within-patch change (14.14.600.9267)</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-07-12 11-52-38</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.14.600.5281 -> 14.14.600.9267</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-07-11 10-41-39</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.14.600.2307 -> 14.14.600.5281</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-07-10 11-49-24</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.14.599.8471 -> 14.14.600.2307</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-07-09 10-10-45</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.14.598.6392 -> 14.14.599.8471</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-07-08 10-46-29/td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-07-07 10-45-30/td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-07-05 20-03-02/td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-07-04 10-13-23/td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-07-03 18-12-37/td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-07-02 10-51-09</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Live: 14.13.596.7996 -> 14.13.598.9749</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-07-01 12-09-34/td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-06-30 10-47-11</td>
			<td style="text-align:center;">2</td>
			<td>No changes</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-06-29 12-02-21</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.14.598.2781 -> 14.14.598.6392</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-06-28 10-57-03</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Live: Within-patch change (14.13.596.7996)</li>
						<li>PBE: 14.14.597.9446 -> 14.14.598.2781</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-06-27 11-19-04</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Live: Within-patch change (14.13.596.7996)</li>
						<li>PBE: 14.14.597.5791 -> 14.14.597.9446</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-06-26 14-31-03</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>Live: 14.12.594.4901 -> 14.13.596.7996</li>
					</ul>
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-06-26 10-35-28</td>
			<td style="text-align:center;">2</td>
			<td>
				CDragon: <br>
					<ul style="list-style-type: disc; margin-left: 20px;">
						<li>PBE: 14.13.596.7996 -> 14.14.597.5791</li>
					</ul>
				DDragon: 14.12.1 -> 14.13.1
			</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-06-24 15-52-48</td>
			<td style="text-align:center;">2</td>
			<td>添加了版本信息。<br>Added patch information.</td>
		</tr>
		<tr>
			<td style="text-align:center;">2024-06-24 14-12-56</td>
			<td style="text-align:center;">1</td>
			<td>添加了关键数据资源。<br>Added key data resources.</td>
		</tr>
	</tbody>
</table>