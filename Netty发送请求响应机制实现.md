#### 主要利用线程的future，以及CountDownLatch来进行加锁解锁的等待机制

##### 1.利用线程的future同步等待，设置超时时间，如果超时，则强制结束
```
	/**
	 * 同步调用执行,超时等待为5s
	 * @param projectInfo
	 * @param arrays
	 * @param validUrls
	 * @param qpsConfig
	 * @param loadId
	 */
	public static void syncSpeed(final ProjectInfo projectInfo, final AmazonAgentGroupMachine[] arrays,
			final List<ProjectUrlInfo> validUrls, final Map<String, Integer[]> qpsConfig, final String loadId) {
		Future<String> future = null;
		try {
			future = startSpeed(projectInfo, arrays, validUrls, qpsConfig, loadId);
			String futureResult = future.get(5000, TimeUnit.MILLISECONDS);
			logger.error("speend response success:" + futureResult);
		} catch (InterruptedException e) {
			future.cancel(true);
		} catch (ExecutionException e) {
			future.cancel(true);
		} catch (TimeoutException e) {
			//如果超时,则说明未完成
			logger.error("speend response timeout:5s");
			future.cancel(true);
		} catch (IOException e) {
			logger.error("ioecsoipe,", e);
			future.cancel(true);
		}
	}
```
##### 2.执行利用CountDownLatch，等待netty的响应
```
	/**
	 * 调速同步等待
	 * @param projectInfo
	 * @param arrays
	 * @param validUrls
	 * @param qpsConfig
	 * @param loadId
	 * @return
	 * @throws IOException
	 */
	private static Future<String> startSpeed(final ProjectInfo projectInfo, final AmazonAgentGroupMachine[] arrays,
			final List<ProjectUrlInfo> validUrls, final Map<String, Integer[]> qpsConfig, final String loadId)
					throws IOException {
		return pool.submit(new Callable<String>() {
			@Override
			public String call() throws Exception {
				latch = new CountDownLatch(arrays.length);
				for (int i = 0; i < arrays.length; i++) {
					AmazonAgentGroupMachine machine = arrays[i];
					Messages.Command.SpeedMsg.Builder msg = Messages.Command.SpeedMsg.newBuilder();
					msg.setProjectId(projectInfo.getId());
					msg.setLoadId(loadId);

					for (ProjectUrlInfo urlInfo : validUrls) {
						String dataName = getDataName(urlInfo);
						if (StringUtils.isNotEmpty(dataName) || urlInfo.isQuickTest()) {
							int qps = qpsConfig.get(urlInfo.getId().toString())[i];
							msg.addUrlQpsBuilder().setUrlId(urlInfo.getId()).setSpeed(qps);
						}
					}
					//发出请求
					ServerContext.getCommandCenter().doSpeed(machine.getDnsIp(), msg);
				}
				logger.error("send speedup command success and wait");
				//等待2s的时间
				latch.await();
				return "success";
			}
		});
	}
```
##### 3.专门的线程接收消息，收到消息后解锁countDown，并保存数据到agentIdMaps中
```
/**
 * Created by xiaofen on 15/12/3.
 * <pre>
 *     专门处理agent返回响应的
 *     现在暂时只处理speed
 * </pre>
 */
public class SpeedFBProcessor extends FeedBackProcessor {
	private static Logger				logger		= LoggerFactory.getLogger(SpeedFBProcessor.class);
	/** 保存已经收到响应的agentid**/
	private static Map<String, String>	agentIdMaps	= new ConcurrentHashMap<String, String>();

	public SpeedFBProcessor() {
		setCommandType(Messages.CommandType.SPEED);
	}

	public static Map<String, String> getFBAgentMap() {
		return agentIdMaps;
	}

	public static List<String> getFBAgentIds() {
		List<String> contents = new ArrayList(agentIdMaps.values());
		return contents;
	}

	@Override
	public void process(ChannelHandlerContext ctx, Messages.Feedback feedback) throws Exception {

		ClientConnection conn = getConnection(ctx);
		if (conn == null) {
			ctx.close();
			fireFailed(conn, "not register yet");
			return;
		}
		synchronized (this) {
			agentIdMaps.put(conn.getAgentId(), conn.getAgentId());
			//收到一个回复
			ServerCommandSync.getSpeedCountDownLatch().countDown();
		}
		logger.error("speed response from agent success,agentid is:" + conn.getAgentId());
	}
}

```