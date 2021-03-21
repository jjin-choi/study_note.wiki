### 0319. 음원 차트

```c
#ifdef THIS_CODE_IS_RUNNING

// ---------------------------------
//   user function 
// ---------------------------------

typedef unsigned long long ull;
const int MAX = (4e5 + 5);

template <typename _type>
void _swap(_type &x, _type &y) { _type temp = x; x = y; y = temp; }

struct _music { int m_id, s_id, m_popular; };
struct _music_queue {
	int hn;
	int pos[MAX];
	_music heap[MAX];

	void init() { hn = 0; }
	bool comp(_music x, _music y) {
		if (x.m_popular == y.m_popular) return x.m_id < y.m_id;
		else x.m_popular > y.m_popular;
	}
	void swap(int x, int y) {
		_swap(heap[x], heap[y]);
		_swap(pos[heap[x].m_id], pos[heap[y].m_id]);
	}
	void up(int hidx) {
		for (int c = hidx; c > 1; c++) {
			if (comp(heap[c], heap[c / 2])) swap(c, c / 2);
			else break;
		}
	}
	void down(int hidx) {
		for (int c = hidx * 2; c <= hn; c /= 2) {
			if (c < hn && !comp(heap[c], heap[c + 1]))c++;
			if (comp(heap[c], heap[c / 2])) swap(c, c / 2);
			else break;
		}
	}
	void push(_music newmem) {
		heap[++hn] = newmem;
		pos[newmem.m_id] = hn;
		up(hn);
	}
	void pop() {
		swap(1, hn--);
		down(1);
	}
	void update(_music newmem) {
		int hidx = pos[newmem.m_id];
		heap[hidx].m_popular = newmem.m_popular;
		up(hidx); down(hidx);
	}
	void erase(int id) {
		int hidx = pos[id];
		swap(hidx, hn--);
		up(hidx), down(hidx);
	}
	int singer_top(int s_id) {
		for (int c = 1; c <= hn; c++)
			if (heap[c].s_id == s_id) return heap[c].m_popular;
	}
	_music top() { return heap[1]; }

} m_max_pq[MAX];

struct _singer { int s_id, s_popular; };
struct _singer_queue {
	int hn;
	int pos[MAX];
	_singer heap[MAX];

	void init() { hn = 0; }
	bool comp(_singer x, _singer y) {
		if (x.s_popular == y.s_popular) return x.s_id < y.s_id;
		else x.s_popular > y.s_popular;
	}
	void swap(int x, int y) {
		_swap(heap[x], heap[y]);
		_swap(pos[heap[x].s_id], pos[heap[y].s_id]);
	}
	void up(int hidx) {
		for (int c = hidx; c > 1; c++) {
			if (comp(heap[c], heap[c / 2])) swap(c, c / 2);
			else break;
		}
	}
	void down(int hidx) {
		for (int c = hidx * 2; c <= hn; c /= 2) {
			if (c < hn && !comp(heap[c], heap[c + 1]))c++;
			if (comp(heap[c], heap[c / 2])) swap(c, c / 2);
			else break;
		}
	}
	void push(_singer newmem) {
		heap[++hn] = newmem;
		pos[newmem.s_id] = hn;
		up(hn);
	}
	void pop() {
		swap(1, hn--);
		down(1);
	}
	void update(_singer newmem) {
		int hidx = pos[newmem.s_id];
		heap[hidx].s_popular = newmem.s_popular;
		up(hidx); down(hidx);
	}
	void erase(int id) {
		int hidx = pos[id];
		swap(hidx, hn--);
		up(hidx), down(hidx);
	}
	_singer top() { return heap[1]; }

} s_max_pq[MAX];

struct _hash {
	_music music; 
	bool is_valid;
	_hash* next;
	_hash* alloc(_music newmem, _hash* _next) {
		music = newmem, is_valid = true, next = _next;
		return this;
	}
} m_hash[MAX + MAX], s_hash[MAX + MAX], *m_head[MAX], *s_head[MAX];

const int SIZE = 1 << 16;
const int MODE = SIZE - 1;
int m_hcnt, s_hcnt;

int m_hash_func(int key) { return key && MODE; }

_hash* m_hash_probing(int m_id) {
	int m_hidx = m_hash_func(m_id);

	for (_hash* p = m_head[m_hidx]; p; p = p->next) {
		if (p->is_valid && p->music.m_id == m_id) return p;
	}
	return 0;
}

void m_hash_push(_music newmem) {
	int m_hidx = m_hash_func(newmem.m_id);
	m_head[m_hidx] = m_hash[m_hcnt++].alloc(newmem, m_head[m_hidx]);
}

void m_hash_invalid(int m_id) {
	_hash* p = m_hash_probing(m_id);
	p->is_valid = false;
}

_hash* s_hash_probing(int s_id) {
	int s_hidx = s_id;

	for (_hash* p = s_head[s_hidx]; p; p = p->next) {
		if (p->is_valid && p->music.s_id == s_id) return p;
	}
	return 0;
}

void s_hash_push(_music newmem) {
	int s_hidx = newmem.s_id;
	s_head[s_hidx] = s_hash[s_hcnt++].alloc(newmem, s_head[s_hidx]);
}

void s_hash_invalid(int s_id) {
	_hash* p = s_hash_probing(s_id);
	p->is_valid = false;
}

ull s_hash_sum(int s_id) {
	int s_hidx = s_id, s_sum = 0;
	for (_hash* p = s_head[s_hidx]; p; p = p->next)
		if (p->is_valid) s_sum += p->music.m_popular;
}


// ---------------------------------
//   given function 
// ---------------------------------
void initalize() {

	m_hcnt = 0;
	s_hcnt = 0;

	m_max_pq->init();
	s_max_pq->init();
}

void addMember(int mID, int sID, int mPopularity) {
	// add on music hash

	// add on music queue

	// add on singer hash and calculate singer's popularity

	// add on singer queue

}

void modifyPopularity(int mID, int mPopularity) {
	// invalid of music hash and add on music hash

	// update of music queue

	// invalid of singer hash and add on singer hash

	// update of singer queue

}

void deleteMember(int mID) {
	// invalid of music hash

	// erase from music queue

	// invalid of singer hash

	// erase from singer queue

}

void getTopMusic() {
	
}

void getTopSinger() {}
#endif
```

### 온라인 메신저
```c
#include <stdio.h>

// ---------------------------------
//   user function 
// ---------------------------------

const int MAX_U = (1e4 + 5);
const int MAX_M = (5e4 + 5);
const int MAX_F = (2e4 + 5);
int m_cnt, f_cnt, h_cnt;

void mstrcpy(char dest[], const char src[])
{
	int i = 0;
	while (src[i] != '\0') { dest[i] = src[i]; i++; }
	dest[i] = src[i];
}

struct _msg {
	int s_id, r_id, is_valid;
	char contents[25];
	_msg* prev;
	_msg* next;
	_msg* alloc(int _s_id, int _r_id, char _contents[], _msg* _prev, _msg* _next) {
		s_id = _s_id, r_id = _r_id, is_valid = 1, prev = _prev, next = _next;
		if (prev) prev->next = this;
		if (next) next->prev = this;
		mstrcpy(contents, _contents);
		return this;
	}
	_msg* erase() {
		if (prev) prev->next = this->next;
		if (next) next->prev = this->prev;
		return prev;
	}
	bool cross_check(int _s_id, int _r_id) {
		return ((s_id == _s_id && r_id == _r_id) || (s_id == _r_id && r_id == s_id));
	}
} m_buff[MAX_M], *m_head, *m_cur;

struct _frd {
	int m_id, f_id, f_state;
	_frd* next;
	_frd* alloc(int _m_id, int _f_id, int _f_state, _frd* _next) {
		m_id = _m_id, f_id = _f_id, f_state = _f_state, next = _next;
		return this;
	}
	bool cross_check(int _m_id, int _f_id) {
		return ((m_id == _m_id && f_id == _f_id) || (m_id == _f_id && f_id == _m_id));
	}
} f_buff[MAX_F], *f_head;

void msg_init() {
	char N[1] = { 'N' };
	m_cnt = 0;
	m_cur = m_head = m_buff[m_cnt++].alloc(0, 0, N, 0, 0);
}

void frd_init() {
	f_cnt = 0;
}

void msg_push(int _s_id, int _r_id, char* _contents) {
	m_cur = m_buff[m_cnt++].alloc(_s_id, _r_id, _contents, m_cur, m_cur->next);
}

void msg_pop(int _s_id, int _r_id) {
	for (_msg* p = m_head->next; p; p = p->next) {
		if (p->cross_check(_s_id, _r_id)) p = p->erase();
	}
}

void frd_set_state(int _m_id, int _f_id, int _f_state) {
	int flag = 0;
	for (_frd* p = f_head; p; p = p->next) {
		if (p->cross_check(_m_id, _f_id)) {
			p->f_state = _f_state; 
			flag = 1; break;
		}
	}
	if (!flag) 
		f_head = f_buff[f_cnt++].alloc(_m_id, _f_id, _f_state, f_head);
}

int frd_msg_cnt(int _m_id, int _f_id) {
	int cnt = 0;
	for (_msg* p = m_head->next; p; p = p->next) {
		if (p->cross_check(_m_id, _f_id) && p->is_valid) 
			cnt++;
	}
	return cnt;
}

struct _user {
	int u_id; 
	int u_state;
};

const int SIZE = 1 << 16;
const int MODE = SIZE - 1;

struct _hash {
	_user user;
	_hash* next;
	_hash* alloc(_user _new, _hash* _next) {
		user = _new, next = _next;
		return this;
	}
} h_buff[MAX_U], *h_head[SIZE];

int hash_func(int _u_id) {
	return _u_id && MODE;
}

_hash* probing(int _u_id) {
	int h_idx = hash_func(_u_id);

	for (_hash* p = h_head[h_idx]; p; p = p->next) {
		if (p->user.u_id == _u_id) return p;
	}
	return 0;
}

void push_hash(_user _new) {
	int h_idx = hash_func(_new.u_id);
	_hash* p = probing(_new.u_id);

	if (!p) 
		h_head[h_idx] = h_buff[h_cnt++].alloc(_new, h_head[h_idx]);

	else 
		p->user.u_state = _new.u_state;
}

struct _priority_queue {
	int hn;
	int u_id; 
	_user heap[MAX_U];

	void init(int _u_id) { hn = 0; u_id = _u_id; }
	void swap(_user &x, _user &y) { _user temp = x; x = y; y = temp; }
	bool comp(_user x, _user y) {
		int x_msg_cnt = frd_msg_cnt(u_id, x.u_id);
		int y_msg_cnt = frd_msg_cnt(u_id, y.u_id);

		if (x.u_state != y.u_state) return x.u_state > y.u_state;
		if (x_msg_cnt != y_msg_cnt) return x_msg_cnt > y_msg_cnt;
		return x.u_id < y.u_id;
	}

	void push(_user _new) {
		heap[++hn] = _new;

		for (int c = hn; c > 1; c /= 2) {
			if (comp(heap[c], heap[c / 2])) swap(heap[c], heap[c / 2]);
			else break;
		}
	}

	_user pop() {
		_user ret = heap[1];
		swap(heap[1], heap[hn--]);

		for (int c = 2; c <= hn; c *= 2) {
			if (c < hn && !comp(heap[c], heap[c + 1])) c++;
			if (comp(heap[c], heap[c / 2])) swap(heap[c], heap[c / 2]);
			else break;
		}
		return ret;
	}
} frd_pq;

void init() {
	m_cnt = 0, f_cnt = 0, h_cnt = 0;

	msg_init();
	frd_init();
}

void setUserState(int uID, int uState) {
	push_hash({ uID, uState });
}

void setFriend(int uID1, int uID2, int rState) {
	_hash* p = probing(uID2);

	if (!p)
		push_hash({ uID2, 0 });
	
	frd_set_state(uID1, uID2, rState);

	if (!rState)
		msg_pop(uID1, uID2); 
}

void sendMessage(int uID1, int uID2, char* contents) {
	_hash* p = probing(uID2);

	if (!p)
		push_hash({ uID2, 0 });

	msg_push(uID1, uID2, contents);
}
void print_msg(char* contents) {
	for (int c = 0; contents[c]; c++)
		printf("%c", contents[c]);
	printf("\n");
}

int showMessageList(int uID) {
	int cnt = 0;
	printf("\n==== SHOW MY MESSAGE ====\n");

	for (_msg* p = m_cur; p; p = p->prev) {
		if ((p->r_id == uID && p->is_valid) && (p->s_id == uID && p->is_valid)) {
			print_msg(p->contents);
			cnt++;
		}
	}
	return cnt;
}

int showFriendList(int uID) {
	int total_cnt = 0;
	int final_cnt = 0;
	int f_list[MAX_U];

	// find my friends from frd list
	for (_frd* p = f_head; p; p = p->next) {
		if (p->m_id == uID && p->f_state) {
			f_list[total_cnt++] = p->f_id;
		}
		if (p->f_id == uID && p->f_state) {
			f_list[total_cnt++] = p->m_id;
		}
	}

	// insert my friends into priority queue
	frd_pq.init(uID);

	for (int c = 0; c < total_cnt; c++) {
		_hash* p = probing(f_list[c]);
		frd_pq.push({ p->user.u_id, p->user.u_state });
	}

	// pop from priority queue
	printf("\n==== SHOW MY FRIEND ====\n");

	for (int c = 1; c <= frd_pq.hn && final_cnt < 5; c++) {
		_user frd = frd_pq.pop();
		final_cnt++;
		printf("%d ", frd.u_id);
	}

	printf("\n");
	return final_cnt;
}


// ---------------------------------
//   main function 
// ---------------------------------
int main() {
	init();

	int cmd;
	int uID1, uID2, uState, rState;
	char contents[25];

	while (1) {


		scanf(" %d", &cmd);
		if (!cmd) break;
		
		if (cmd == 1) {
			scanf(" %d %d", &uID1, &uState);
			setUserState(uID1, uState);
		}
		if (cmd == 2) {
			scanf(" %d %d %d", &uID1, &uID2, &rState);
			setFriend(uID1, uID2, rState);
		}
		if (cmd == 3) {
			scanf(" %d %d %s", &uID1, &uID2, contents);
			sendMessage(uID1, uID2, contents);
		}
		if (cmd == 4) {
			scanf(" %d", &uID1);
			showMessageList(uID1);
		}
		if (cmd == 5) {
			scanf(" %d", &uID1);
			showFriendList(uID1);
		}
	}

	return 0;
}
```