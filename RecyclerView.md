# 리사이클러뷰 란?  
----
사용자가 관리하는 많은 수의 데이터 집합(Data Set)을 개별 아이템 단위로 구성하여 화면에 출력하는 뷰 그룹(ViewGroup)이며, **한 화면에 표시되기 힘든 많은 수의 데이터를 스크롤 가능한 리스트로 표시해주는 ‘위젯’**이다.<br><br>

### 리사이클러뷰를 선택한 이유

- 프로젝트의 UI상에서 캘린더 일정을 보여주는 부분은 리스트뷰로 표시할 수 있지만 리스트뷰를 사용하면 스크롤시 getView()메소드를 계속 호출해서 재사용성이 떨어지게 되고 inflate와 findViewById를 연속적으로 발생시키면 메모리와 성능에 악영향을 미칠 수 있다.<br> 하지만 리사이클러 뷰는 onCreateViewHolder()를 사용하여 새롭게 생성될 때만 호출하면된다.<br>
이런한 점을 고려하여 리스트뷰보다 유연하고 성능이 향상된 리사이클러뷰를 사용하였다.

### 리사이클러뷰의 장점

- 강제적인 ViewHolder의 적용으로 View의 재사용을 가능하게 해준다.<br>
- 많은 데이터를 리스트 형태로 제공이 가능하다.<br>
- item에 대한 뷰의 변형이나 애니메이션을 이용할 수 있다.<br>
- LayoutManager를 통해서 아이템의 배치 방법을 다양하게 적용할 수 있다.<br>

### 리사이클러뷰를 위한 구성요소 역할
- RecyclerView : 사용자 데이터를 리스트 형태로 화면에 표시하는 컨테이너 역할을 한다.
- Adapter : 기존의 ListView에서 사용하느 Adapter와 같은 개념으로 데이터와 아이템에 대한 View를 생성한다.
- ViewHolder : 재활용 View에 대한 모든 서브 View를 보유한다.
- LayoutManager : 아이템 항목을 어떻게 배치하는가 결정한다.
- ItemDecoration : 아이템 항목에서 서브 View에 대한 처리를 한다.
- ItemAnimation : 아이템 항목이 추가, 삭제되거나 정렬될 때 애니메이션 처리를 할 수 있다.<br>

### 각 구성 요소의 메소드 기능 및 구현<br>
![리사이클러뷰](https://t1.daumcdn.net/cfile/tistory/997123455C88BD1A01)<br>
그림1. 리사이클러뷰 구성요소 및 구조  (출처 : 
[https://recipes4dev.tistory.com/154](https://recipes4dev.tistory.com/154))<br><br>
1. Adapter<br>
	* onCreateViewHolder(ViewGroup parent, int viewType) : 뷰 홀더를 생성하고 뷰를 붙여주는 부분이다.<br>
	<pre>
	<code>
	@NonNull
	@Override
	public RecyclerViewHolder onCreateViewHolder(@NonNull ViewGroup parent, 
	int viewType) {
			context = parent.Context();
			inflater = (LayoutInflater)context.getSystemService(Context.LAYOUT_INFLATER_SERVICE);
        	view = inflater.inflate(R.layout.activity_recyclerview, parent, false);
        	viewHolder = new RecyclerViewHolder(view);	
        	return viewHolder;
        }
   </code>
   </pre>
	* onBindViewHolder(CustomViewHolder holder, int position) : 재활용이 되는 뷰가 호출하여 실행	되는 메소드, 뷰 홀더를 전달하고 어댑터는 position의 데이터를 결합시킨다.<br>
	<pre>
	<code>
	@Override
    public void onBindViewHolder(@NonNull RecyclerViewHolder holder, 
    int position) {
        		holder.imageView.setImageResource(recyclerDataList.get(position).getImageIndex());
        		holder.dateView.setText(recyclerDataList.get(position).getDate());
        		holder.titleView.setText(recyclerDataList.get(position).getTitle());
        		holder.contensView.setText(recyclerDataList.get(position).getContents());
    }
   </code>
   </pre>
	* getItemCount() : 데이터의 개수 반환<br>
	 <pre>
	<code>
	@Override
    public int getItemCount() {
        	return recyclerDataList.size();
    }
    </code>
    </pre>
	* 호출순서 : getItemCount() -> onCreateViewHolder() -> onBindViewHolder()<br><br>
2. LayoutManager<br>
	* LinearLayoutManager : 수평 또는 수직방향, 일렬로 아이템 뷰 배치<br>
	* GridLayoutManager : 바둑판 모양의 격자(Grid) 형태로 아이템 뷰 배치<br>
	* StaggeredGridLayoutManager : 엇갈림 격자 형태로 아이템 뷰 배치<br>
	<pre>
	<code>
	@Override
    public class MainAcitivity extends AppcompatActivity {
   		 	private RecyclerView recyclerView;
    		private LinearLayoutManager manager;
    		// 코드계속	...
		    @Override
		    protected void onCreate(Bundle savedInstanceState){
		   	 		super.onCreate(savedInstanceState);
		        	setContentView(R.layout.activity_main);
		       		 // 코드계속...
		        	recyclerView = findViewById(R.id.recyclerViewId);
		        	manager = new LinearLayoutManager(this,LinearLayoutManager.VERTICAL,false);
		        	 //... 코드계속		
		    }
	}
    </code>
    </pre>
3. ViewHolder
	* UI를 수정할 떄마다 부르는 findViewById()를 뷰홀더 패턴을 이용해 한번만 호출한다.<br>
	<pre>
	<code>
        public class RecyclerViewHolder extends RecyclerView.ViewHolder {
    		CircleImageView imageView;
    		TextView dateView;
    		TextView titleView;
    		TextView contensView;
			public RecyclerViewHolder(@NonNull View itemView) {
        		    super(itemView);
        		    imageView = itemView.findViewById(R.id.imageId);
        		    dateView = itemView.findViewById(R.id.dateId);
        		    titleView = itemView.findViewById(R.id.titleId);
        		    contensView = itemView.findViewById(R.id.contentsId);
    		}
        }
	</code>
	</pre>
4. ItemAnimator<br>
    * notifyItemChangerd(int position), notifyItemInserted(int position), notifyItemRemoved(int p	osition)을 ItemAnimator를 통해 특정 아이템에 대한 삽입,삭제,이동 애니메이션을 방생시킨다.<br>
	
### 리사이클러뷰 워크플로우<br>
![리사이클러뷰](https://t1.daumcdn.net/cfile/tistory/99C3A8365C88BD1A2F)<br>
그림1. 리사이클러뷰 워크플로우 (출처 : 
[https://recipes4dev.tistory.com/154](https://recipes4dev.tistory.com/154))<br><br>
1. 메인액티비티에 리사이클러뷰 추가 -> 아이템 뷰 레이아웃 추가 -> 리사이클러뷰 어댑터 구현 -> Getter/Setter 생성(Data)->어댑터(setAdapter), 레이아웃매니저 지정

<br>**참고링크**<br>
 [https://woovictory.github.io/2019/01/03/Android-Diff-of-ListView-and-RecyclerView/](https://woovictory.github.io/2019/01/03/Android-Diff-of-ListView-and-RecyclerView/) <br>
[https://recipes4dev.tistory.com/154](https://recipes4dev.tistory.com/154)